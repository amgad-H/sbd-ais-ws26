# Exercise 8: The crash report, live

## 1. My decision

I chose architecture B: alert early, correct later. My query uses a watermark of 30 s and output mode update.

Why B:

- The example (watermark 5 s, append) was fast enough for the on-call engineer (p95 6.9 s), but the operations team only got 86.7 % correct rows. The watermark of 5 s is too short, because records come up to 30 s late. Spark simply drops late crashes, so 54 problems were missing and 32 had a wrong count.
- A (watermark 30 s, append) would fix the report, but every alert would only be written after the watermark passes the end of the interval. That means about 30 s after the interval ends, so the on-call engineer (max 20 s) would not be served.
- C (fast stream plus batch over the lake) would also work, but it means running two systems for the same report. The alerts and the report can also disagree. In the example run, 54 problems were never paged because their crashes came late, and with C the pager would still miss them.
- B serves both teams with one query. In update mode an alert is written in the micro-batch where a user reaches 3 crashes, so the on-call engineer does not wait for the watermark. The 30 s watermark only decides how long Spark keeps the counts, so late crashes still get counted and a new message is written with the new count.

What it costs:

- Every reader of crash_alerts has to handle more than one message per key. The pager has to keep only the first message, and the operations team has to keep the latest one. A reader that just takes every message would get wrong results.
- The page often has count 3 even if the final count is 4 or 5. The page means "there is a problem", not "this is the final number".
- A count is only final 30 s after the interval ends (when the watermark passes it). Before that it can still change.
- Spark keeps more state, because every interval stays open for 30 s after it ended (about 2,000 to 2,500 state rows instead of a few hundred).

## 2. My query in Spark

The query runs in micro-batches. Each micro-batch reads the new offsets from logs, updates the counts per interval and user, writes the changed rows (with more than 2 crashes) to crash_alerts and then notes in the checkpoint that the batch is done. The counts are the state, and they are saved with the checkpoint.

![ui-runs](ui-runs.png)

The query list shows two runs of my query: one FAILED (the simulated crash, the error is the SimulatedStop exception from crash_point, wrapped in a Py4JException) and one FINISHED. Both have the same ID (bc68e23f-...) but a different Run ID (de87173d-... and 106a0075-...). The ID belongs to the checkpoint, the Run ID is new for every start. So the restart reused the checkpoint: the offsets where it stopped and the state with the counts. It did not start at "latest" again. The failed run stopped at batch 74, which was written to Kafka but not noted as done, so the new run did batch 74 again and then continued to batch 215. The example's two runs (afbee410-...) look the same.

The checkpoint behaves like architecture A of Exercise 7 (the state file): the position is kept in a separate place from the data, and it is saved only after the data is written. If it crashes in between, the next run starts from the old position and writes the same records again. That is exactly the problem why I did not choose A in Exercise 7, and here it gives the 4 repeats. So towards Kafka it is at least once, not exactly once. It is not like my architecture B from Exercise 7, because there the position was read from the lake itself and the data became visible in one rename. Here the messages are already in crash_alerts as soon as they are written, they cannot stay invisible in a staging folder.

| my query (watermark 30 s, update) | the example (watermark 5 s, append) |
|---|---|
| <img src="ui-delay.png"> | <img src="ui-delay-example.png"> |

A micro-batch takes about 400 to 650 ms (mostly around 600 ms) and reads about 1,000 to 1,300 records. The Global Watermark Gap is about 30 s the whole time, so the watermark is always 30 s behind the newest event time.

Why my alert delay is p50 -1.0 s and p95 17.0 s: in update mode the watermark does not delay the alerts. An alert is written in the micro-batch where the third crash arrives, so the delay is basically "when did the third crash arrive" plus less than a second for the batch. For half of the problems this happens before the interval is even over, that is why p50 is negative. The slow pages are problems where one of the crashes arrived late (up to 30 s), so the user only reached 3 crashes when the late record came in. These are a few percent of the problems, and p95 is 17.0 s, so it is still under 20 s but not by much. In the example (append) it was different: all rows of an interval were written together, once the watermark (5 s gap) passed the end of the interval, plus about 1 to 2 s for the next micro-batch, so about 7 s for everything.

Compared with the example on the right, the micro-batches take about the same time (mostly around 600 ms), so the speed of Spark is not the difference. The difference is the Global Watermark Gap: about 5 to 6 s in the example instead of 30 s in mine. In append mode this gap is the delay, because a row is only written when the watermark passes the end of its interval. In my query the gap is 30 s, but it does not matter for the alerts because update mode does not wait for the watermark.

| my query | the example |
|---|---|
| <img src="ui-state.png"> | <img src="ui-state-example.png"> |

What the query keeps: the total state rows go up and down between about 2,000 and 2,500. These are the counts per interval and user for every user with at least one severe crash (the filter crash_count > 2 comes after the aggregation, so Spark has to keep all counts, also the ones that are still 1 or 2). With a 30 s watermark about 3 to 4 intervals are open at the same time. Every 10 s the watermark passes the end of one more interval and Spark removes it, that is the spikes of about 600 removed state rows. About 40 to 80 state rows are updated per micro-batch. The memory for the state is around 500 to 650 KB.

What the query loses: the late rows dropped by watermark are 0 the whole time. Because the watermark is 30 s and records are at most 30 s late, no late crash was thrown away. In the example with 5 s, Spark dropped late crashes, and that is exactly why its report was wrong.

The example on the right keeps only about 400 to 1,000 state rows (about 130 to 300 KB), so less than half of mine, because with 5 s only 1 to 2 intervals are open at the same time. It also removes about 600 rows every 10 s, but much earlier after the interval ends. The big difference is the last chart: the example drops late rows in almost every micro-batch (up to 6 per batch). Each of those can be a crash that is missing from the count, which gives the missing problems and wrong counts in its report. So the trade is simple: my query keeps about 2 to 3 times more state, and in exchange it loses nothing.

## 3. The pager

In my run there were 852 messages in crash_alerts and the pager made 659 pages out of them. It ignored:

- 189 updates: the same key with a new count. My architecture produces them on purpose, because in update mode Spark writes a new version of the row whenever the count changes, for example when a user goes from 3 to 4 crashes or a late crash comes in.
- 4 repeats: the same key with the same count. These come from the restart. Batch 74 was already written to Kafka when the crash happened, but it was not noted in the checkpoint, so the restarted run did batch 74 again with the same offsets and the same state and wrote the same 4 alerts again.

Without its if, the pager would page for every message. The on-call engineer would get 852 pages instead of 659, so 193 extra pages for problems they already know about: a new page every time the count of a user goes up, and a second identical page for the 4 repeated alerts. The pager also would not remember the first count anymore, it would end up with the latest count, which is what ops_view does.

## 4. The output of check_all

```
    1 s  query started; writing 2,000 live records/s into `logs`
         watch it in the Spark UI (http://localhost:4040 -> Structured Streaming) and the topic crash_alerts in Kafka UI
   46 s  the query stopped right after writing alerts (simulated crash)
   48 s  query restarted from its checkpoint
  131 s  260,000 records written (13,014 late); waiting until the query has processed them

THE CHECK: 260,000 log records in 130 s, 13,014 of them late (by up to 30 s);
           your query was stopped once and restarted from its checkpoint.
THE TRUTH: 659 problems (a user with more than 2 severe crashes in one 10-second interval) in 8 intervals,
           counted over every record written, late ones included.

ON-CALL ENGINEER: a page at most 20 s after the interval ends, for 95 % of the problems
  delay of the page after the interval ends             p50 -1.0 s · p95 17.0 s       MET
    (negative: paged before the interval was over)
  problems paged                                        659 of 659 (100.0 %)
  messages in crash_alerts → pages                      852 → 659
    ignored: repeats (written again after the restart)  4
    ignored: updates (a new count, same problem)        189

OPERATIONS TEAM: a correct report, at least 99 % of the rows right, late records included
  rows correct (right problem, right count)             659 of 659 (100.0 %)          MET
    missing: a problem not in the report                0
    wrong count                                         0
    extra: in the report, but not a problem             0
  read from                                             ops_view(messages)

RESULT: on-call engineer served (p95 17.0 s, needs ≤ 20 s) · operations team served (100.0 % correct, needs ≥ 99 %)
```

For comparison, the example (watermark 5 s, append) got: on-call served (p95 6.9 s), but only 593 of 647 problems paged, and the operations team not served (86.7 % correct).
