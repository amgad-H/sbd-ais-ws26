# Exercise 9: The dashboard, on demand

## The example

The example runs both panels on the raw records without any index. Only fresh, correct and new questions were met. It was not fast (the screens had to stop after 8 s because the queries piled up) and it did not scale. The crash report scanned 2,172,949 values to find 10,733 rows, so its work is finding. The error rate has no WHERE and read all 2,120,000 records, so its work is counting. Both touch the whole log on every refresh, and with 10 refreshes per second that is too much for 2 cores.

## 1. My design

I chose B: precompute inside the table logs, the same design for both panels.

- Ingestion transforms compute two new columns once per record when Pinot reads it: interval_start (the start of the 10 second interval) and severe_crash (1 if the content mentions a crash and the severity is High or Critical, else 0).
- A star-tree index on interval_start, status, severe_crash and user_id. When a segment is sealed, Pinot adds up COUNT(*) for every combination of these columns, so the counts are already there when a screen asks.

Crash report: the expensive part was finding the severe crashes with a regex on content. Now the regex runs only once per record, at write time, and the query just filters severe_crash = 1 and groups by interval_start and user_id. Both of these are star-tree columns, so Pinot reads the precomputed counts instead of the records.

Error rate: the expensive part was counting every record. An index cannot help with that, because an index only finds rows. But per interval there are only 3 statuses, so millions of records become a few rows, and that is exactly where precomputing pays. The query groups by interval_start and status, so it also uses the star-tree.

The raw records stay in logs, so the new questions still work on the same table.

Alternative I rejected: A, an inverted index and a text index on the raw records (I did not try it, so this is an argument). For the crash report it would help, because TEXT_MATCH(content, 'crash') and the inverted index on severity would find the crashes without scanning everything. But the error rate has no WHERE, so there is nothing to find. It would still read and count every record, which means it would still touch over 2 million records per query and would not scale. I also thought about C (a rollup table). It would work too, but then Pinot reads the topic twice and I have two tables. B does the same work in one table.

What it costs:

- logs stores 2,360,000 rows and 492 MB in its sealed segments. The example stored 2,240,000 rows in 427 MB, so per record my table is about 10 % bigger (two extra columns and the star-tree).
- Reading the topic got slower: 33 s instead of 25 s, because every record goes through the transforms and every sealed segment builds a star-tree.
- The newest records are still read one by one, because the star-tree is only built when a segment is sealed. That is why the crash report still scans 240,000 values in the filter: the records of the 4 consuming segments. There are at most 4 consuming segments of at most 100,000 records each, so this part does not grow with the log.
- The rule in the transforms is fixed. A new panel, for example crashes of any severity, needs a new column like any_crash (a new transform without the severity part) and that column in the star-tree. Records that were already read keep their old values, so I would have to create the table again and let Pinot read the whole topic again (it starts from the first offset, so that works, it just takes time). Until then the new panel could only run on the raw records with the regex, which is slow again.

## 2. Inside Pinot

![ui-stats](ui-stats.png)

I ran my crash report and the example's crash report in the Query Console after the check (both on the same 2,360,000 records):

| | example | mine |
|---|---|---|
| timeUsedMs | 937 | 12 |
| numEntriesScannedInFilter (values scanned to find the rows) | 2,452,246 | 160,000 |
| numDocsScanned (records read) | 18,795 | 17,848 |
| numEntriesScannedPostFilter (values read to count) | 37,590 | 48,476 |
| touched (filter + read) | 2,471,041 | 177,848 |

So my crash report touches about 14 times less and is about 78 times faster. The difference is almost all in finding: the example runs the regex over the content of every record, mine looks at severe_crash only in the consuming segments (160,000 records, the 4 segments that are not sealed yet) and uses the star-tree for the rest. The records read are about the same, but in my query most of them are star-tree rows that each stand for a count, not raw records.

![ui-plan](ui-plan.png)

Read from the bottom up: FILTER_STARTREE_INDEX finds the rows in the star-tree (severe_crash = 1), DOC_ID_SET and PROJECT take the precomputed count__* with user_id and interval_start, GROUP_BY adds them up per interval and user, COMBINE_GROUP_BY merges the segments, and BROKER_REDUCE applies the HAVING count > 2. The plan says numSegmentsForThisPlan:22, so this is the plan for the 22 sealed segments. The 4 consuming segments have no star-tree yet and are read record by record, which is where the 160,000 values in the filter come from.

![ui-segment](ui-segment.png)

Pinot remembers how far it has read the topic in the segments themselves. The sealed segment logs__0__0 holds startOffset 0 and endOffset 100000 of partition 0, so the position is stored together with the data. Pinot uses no consumer group and no extra state file. After a restart it continues after the endOffset of the last sealed segment and reads the consuming part again, which is fine because the consuming segment was never written to disk. That is architecture B of Exercise 7 (the lake is the truth): the position is read from the data itself, and sealing a segment is like publish, one step after which the records are final. The consuming segment is like the staging folder: if Pinot stops, it is thrown away and read again.

Late records without a watermark: the dashboard is pull, not push. Every query computes the panel over every record Pinot has read so far. A late record is just one more row with an old interval_start (the transform uses its event time), so the next query simply counts it in the right interval. There is no moment where an interval is "done", so there is nothing to wait for. In my check both panels were 100 % correct with 6,019 late records.

What that costs compared with Exercise 8:

- Every refresh of every screen computes the panels again, 20 queries per second here. In Exercise 8 Spark computed each count once and pushed it.
- Pinot has to keep all raw records (492 MB) to be able to count a late record at any time. Spark only kept the open counts (about 2,000 state rows, around 600 KB) and threw an interval away after the watermark.
- A row on the dashboard is never final, it can still change if a very late record comes. In Exercise 8 an interval was final after the watermark.
- There are no alerts. If the on-call engineer wants to be paged, someone has to ask.

## 3. The output of check_all

```
tables logs created; Pinot reads the topic `logs` (2,240,000 records) into them
  ...   0 s  records read: logs: 439
  ...  15 s  records read: logs: 1,200,000
  ... all of the topic read after 33 s
   36 s  writing 2,000 live records/s into `logs` for 60 s; from 5 s on, 50 screens refresh the dashboard every 5 s (10 refreshes/s, both panels)
   86 s  450 dashboard refreshes done; waiting for the last answers
   96 s  120,000 live records written (6,019 late); waiting until Pinot has read them

THE CHECK: Pinot read the topic (2,240,000 records before the check) into logs in 33 s;
           then 120,000 live records in 60 s, 6,019 of them late (by up to 30 s),
           while 50 screens refreshed the dashboard every 5 s (10 refreshes/s, both panels).
THE TRUTH: counted over every live record written, late ones included, in 5 complete 10-second intervals:
           145 problems (crash report) and 15 rows (error rate).

FAST: each panel answers in at most 100 ms (p95), at 10 refreshes/s
  crash report: time per answer, 50 screens refreshing      p50 12 ms · p95 17 ms             MET
    time per answer alone (one query, nothing else running) 26 ms
  error rate: time per answer, 50 screens refreshing        p50 6 ms · p95 9 ms               MET
    time per answer alone (one query, nothing else running) 13 ms

SCALES: each panel touches at most 1,000,000 records per query (scanned to find the rows + read),
        so that it stays fast when the log grows
  crash report: records touched per query                   254,201                           MET
    values scanned to find the rows (filter)                240,000
    records read (the rows found)                           14,201
    values read to count them (aggregate)                   35,954
  error rate: records touched per query                     240,201                           MET
    values scanned to find the rows (filter)                0
    records read (the rows found)                           240,201
    values read to count them (aggregate)                   480,603

FRESH: a record counts on the dashboard at most 5 s after it was written (p95)
  delay until a live record counts (error rate)             p50 0.0 s · p95 0.1 s             MET

CORRECT: at least 99 % of the rows of each panel right, late records included
  crash report: rows right                                  145 of 145 (100.0 %)              MET
  error rate: rows right                                    15 of 15 (100.0 %)                MET

NEW QUESTIONS: answered from the table `logs` within 5 s, without changing any table
  what happened to one user? (their last 20 failures)       6 ms                              MET
  which IP addresses caused the most vulnerability alerts?  635 ms                            MET

COST: what the tables store
  logs: rows                                                2,360,000
  logs: size of its sealed segments                         492 MB

RESULT: fast · scales · fresh · correct · new questions answered
```

For comparison, the example: crash report 1,009 ms alone and 2,183,682 records touched, error rate 69 ms alone and 2,120,000 touched, the screens stopped after 8 s, so not fast and not scales.
