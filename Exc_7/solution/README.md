# Exercise 7: From the log to the lake

## The example (section 1)

The example job calls read_new(None) every time, so it always starts at offset 0 of the topic. It doesn't remember where it stopped. So the second run copied all 2,000,000 records again, and the checker found exactly 2,000,000 duplicates (every record was in the lake twice).

## 1. My decision: Architecture B ("the lake is the truth")

I chose B. The job finds out where it stopped by looking at the lake itself (lake_position()), writes each run to a staging folder first, and then moves it into the lake with one rename (publish()).

I didn't choose A (state file) because writing the data and saving the state are two separate steps, and the job can crash between them. If it crashes after writing but before save_state, the next run starts again from the old position and writes the same records again, which gives duplicates. The basic problem is that the state file and the lake can say different things.

C (remove duplicates when reading) would pass the checker too, but only because every reader has to go through the dedup view. The duplicates and half-written runs stay in the lake for good, the lake keeps growing, and every query has to do the dedup work again. I think it's better to fix the problem once when writing than every time someone reads.

With B the position and the data are stored in the same place, so they can never disagree. The only step readers can see is publish, and that's a single rename. So a run is either completely in the lake or not there at all. And I don't need any extra state.

My run_once() (section 3):

```python
def run_once():
    # 1. where did the last run stop? -> ask the lake itself
    start = lake_position()
    # 2. read what is new
    new = read_new(start)
    # 3. write it to STAGING (nobody reads it), then publish in one atomic step
    run = write_files(new, STAGING)
    publish(run)
    # 4. nothing to remember: the published files ARE the position
```

## 2. Explaining my result

All five situations pass, and there were never any duplicates or missing records.

In the first run the lake is empty, so lake_position() returns None and the job copies all 2,000,000 records.

When new records arrive, lake_position() returns the highest offsets that are already in the lake, so the job only reads the 100,000 new records (2,100,000 in total).

When there is nothing new, read_new returns nothing, so the lake stays at 2,100,000. This run took only 0.1 s.

When the run stops while writing, the half-written files are only in STAGING, and nobody reads that folder. Right after the crash the lake still has 2,100,000 records. The checker shows 100,000 as "not loaded", which just means they are in the topic but not in the lake yet. That's not a problem, because they aren't missing for good and there are no duplicates. The next run asks the lake again, gets the same position as before, and loads them (2,200,000).

When the run stops after writing but before publish, it's the same situation. The finished folder is still in STAGING, so the lake shows the old position. The next run writes those 100,000 records again into a new staging folder and publishes it, and they only reach the lake once (2,300,000).

So the lake only changes in the publish step, and that step is atomic. Anything that happens before it doesn't count, and the next run just repeats it.

A small downside is that crashed runs leave old folders in STAGING. They're harmless because nobody reads them, but in a real system you would delete them from time to time.

## 3. Output of check_all

```
reset: lake, staging and state deleted

situation                                 in lake  duplicates  missing  not loaded    run  check
-----------------------------------------------------------------------------------------------
1 first run                             2,000,000           0        0           0  13.3s  PASS
2 new records arrive, run again         2,100,000           0        0           0   3.4s  PASS
3 nothing new, run again                2,100,000           0        0           0   0.1s  PASS
4 run stops WHILE writing: right after  2,100,000           0        0     100,000         PASS
  ... then the next run                 2,200,000           0        0           0   3.3s  PASS
5 run stops AFTER writing: right after  2,200,000           0        0     100,000         PASS
  ... then the next run                 2,300,000           0        0           0   3.4s  PASS
-----------------------------------------------------------------------------------------------
Exactly once after every run: YES
```
