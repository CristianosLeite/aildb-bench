# Performance

How a query of aildb is measured, and the figures of each run with the
revisions that made them.

## Where the first figures are

The first measurements, top-10 at 10,000 and 100,000 vectors of 768
dimensions against the Python binding of LanceDB, were made on
2026-11-21 with these programs as they were in `bench/` of aildb, at its
revision `4a21a3e`. Their method, figures and what was decided from them
are in [docs/performance.md of aildb](https://github.com/CristianosLeite/aildb/blob/main/docs/performance.md),
which is not repeated here: the boundaries of each time, what cold means
and how it is verified, how mapped pages count in the peak resident
memory, the inputs, and the comparison with LanceDB.

## What a report says of itself

`make bench` writes `build/bench/report.txt`. Since the programs are
here, its first lines name what made it:

- `aildb-bench`: the revision of this repository, and whether the files
  had changes;
- `aildb`: the revision and the version that `Ailfile.lock` has, which is
  the source `build/aildb` and `build/aildb-times` are compiled from;
- `AIL`: the version of the command and the revision of the checkout it
  is in (`AILREV=` names it for an AIL that is installed);
- the versions of LanceDB, pyarrow and Python, the machine, and the
  filesystem and device of the files.

Each measurement has the command that was run before its figures. A
figure that is written into this document is copied from a report, with
those lines.

## What is measured since 2026-11-22

Besides a process a query without a filter, which the first figures were:

- **A filter.** The generator gives every fourth record the language
  `markdown`, and a path is `src/f<n>.aiw`, fifty records a file. `-l
  markdown` takes a quarter of the records, and `-p src/f12` the files
  `f12`, `f120` to `f129` and so on, about one record of eighteen. LanceDB
  gets the same as a filter applied before the search
  (`starts_with(path, ...)`, `language = ...`), and the answers of the two
  engines are compared before they are timed.
- **A process that stays.** `build/bench-stay` opens a snapshot once
  through the library of aildb (`aildb:src/lib/search.aiw`), reads the
  query and runs the search 21 times, each with its results read back;
  `bench/lance_query.py` with `LANCE_STAY=21` does the same with an open
  table. Run alone, bound to the processor, each says the median and the
  95th percentile of a search after the first. Run in 7 rounds under the
  harness, warm and cold, its moments give the time of the opening (from
  the moment before it: the start of the program for aildb, the end of
  the imports for LanceDB) and of the first search, which is the one that
  reads the vectors from the drive when they are not in memory.
- **1,000,000 records**, a snapshot of 3.1 GB.

## Runs

The package names aildb 0.2.1 and asks for AIL 0.2.6 since 2026-11-30 (it named aildb
0.2.0, for AIL 0.2.5, since 2026-11-29, and aildb 0.1.1, for AIL 0.1.1, since 2026-11-22;
no run was made with either of those). There are two runs: the later one is first.

### 2026-11-30, aildb 0.2.1

`make AIL=../ailang/build/ail bench PY=~/.cache/aildb-bench/venv/bin/python`
printed [reports/2026-11-30-22cfdd8.txt](../reports/2026-11-30-22cfdd8.txt)
on 2026-11-30. Its first lines:

```
aildb-bench: 22cfdd8
aildb: 986121a34c6734e1e2f0e0749cfffc480bc9db9d (version 0.2.1), the revision of Ailfile.lock
AIL: ail 0.2.6, revision 396a06d, the command that built the programs
LanceDB: lancedb 0.41.0, pyarrow 26.0.1, Python 3.12.13
machine: 12th Gen Intel(R) Core(TM) i7-12700H, 20 processors, 63016 MiB, Linux 7.0.0-44-generic
files: ext4 on /dev/nvme1n1p3
```

The revision `396a06d` of AIL is its tag `v0.2.6` with one commit of
documents after it. The machine is the one of the first run; its drive
has another name since. The processes, the rounds and the programs are
those of the run of 2026-11-22, below: processor 2, 101 warm and 31
cold rounds for aildb, 31 and 15 for LanceDB, 7 for a process that
stays, and before every cold round 0 pages of the files were in
memory. The run took 71 minutes.

This is the run on a machine that is left alone which the first one
asked for, as far as that was in the hands of who ran it: nothing was
compiled or tested on the machine meanwhile, and the user's desktop
was open, with a browser. The load average of one minute, read every
minute of the run, was between 0.89 and 6.49 with a median of 2.40,
which has the threads of LanceDB on every processor in it and so does
not say by itself that nothing else ran. What says it is the 95th
percentiles of aildb, which are near their medians where those of the
first run were not: a search in a process that stays at 1,000,000 is
357.543 / 359.540 ms, where it was 382.645 / 556.068.

The tables are made from the report by a program, the one that made
those of the first run, which it still writes as they are below: times
in milliseconds, the median and then the 95th percentile.

#### 10,000 records

A process a query, the wall time of the process:

| Search | File cache | aildb | LanceDB, one processor | LanceDB, every processor |
|---|---|---:|---:|---:|
| no filter | warm | 4.035 / 4.265 | 630.240 / 646.185 | 667.941 / 681.673 |
| no filter | cold | 17.635 / 17.805 | 652.324 / 661.910 | 693.133 / 717.720 |
| `-p src/f12` | warm | 0.555 / 0.603 | 629.142 / 637.922 | 668.005 / 689.470 |
| `-p src/f12` | cold | 2.670 / 2.712 | 650.330 / 657.085 | not run |
| `-l markdown` | warm | 2.049 / 2.116 | 632.626 / 638.839 | 667.674 / 681.480 |
| `-l markdown` | cold | 23.563 / 24.167 | 654.904 / 674.291 | not run |

A process that stays, 21 searches without a filter:

| What | File cache | aildb | LanceDB, one processor | LanceDB, every processor |
|---|---|---:|---:|---:|
| a search after the first, in one process | warm | 3.439 / 3.620 | 11.095 / 17.959 | 18.718 / 26.300 |
| opening the snapshot or the table and reading the query | warm | 0.252 / 0.260 | 1.567 / 1.591 | 3.723 / 4.695 |
| opening the snapshot or the table and reading the query | cold | 0.756 / 0.966 | 12.853 / 13.063 | 15.625 / 16.233 |
| the first search | warm | 4.973 / 5.490 | 29.211 / 29.309 | 32.746 / 36.136 |
| the first search | cold | 16.705 / 16.792 | 41.799 / 43.564 | 48.131 / 50.581 |

#### 100,000 records

A process a query, the wall time of the process:

| Search | File cache | aildb | LanceDB, one processor | LanceDB, every processor |
|---|---|---:|---:|---:|
| no filter | warm | 38.512 / 39.928 | 951.234 / 964.879 | 871.721 / 894.560 |
| no filter | cold | 183.248 / 187.803 | 977.493 / 989.194 | 1005.155 / 1043.049 |
| `-p src/f12` | warm | 4.409 / 4.637 | 911.986 / 956.076 | 866.053 / 891.522 |
| `-p src/f12` | cold | 14.007 / 14.962 | 983.509 / 1028.648 | not run |
| `-l markdown` | warm | 25.240 / 28.762 | 940.251 / 989.069 | 909.264 / 938.531 |
| `-l markdown` | cold | 237.073 / 247.366 | 1011.117 / 1058.073 | not run |

A process that stays, 21 searches without a filter:

| What | File cache | aildb | LanceDB, one processor | LanceDB, every processor |
|---|---|---:|---:|---:|
| a search after the first, in one process | warm | 35.985 / 43.287 | 231.797 / 246.598 | 210.519 / 216.584 |
| opening the snapshot or the table and reading the query | warm | 2.095 / 2.204 | 1.552 / 1.592 | 4.272 / 4.713 |
| opening the snapshot or the table and reading the query | cold | 2.932 / 2.992 | 13.005 / 13.128 | 16.072 / 16.966 |
| the first search | warm | 46.034 / 46.600 | 301.063 / 302.934 | 228.481 / 231.442 |
| the first search | cold | 174.034 / 176.697 | 366.153 / 369.695 | 338.821 / 346.876 |

#### 1,000,000 records

A process a query, the wall time of the process:

| Search | File cache | aildb | LanceDB, one processor | LanceDB, every processor |
|---|---|---:|---:|---:|
| no filter | warm | 386.713 / 393.433 | 3376.812 / 3699.151 | 2650.549 / 2683.837 |
| no filter | cold | 2218.820 / 2228.187 | 3741.593 / 3760.592 | 3708.751 / 3937.813 |
| `-p src/f12` | warm | 43.570 / 44.417 | 3387.457 / 3702.782 | 2649.881 / 2676.183 |
| `-p src/f12` | cold | 146.447 / 150.158 | 3759.659 / 4120.532 | not run |
| `-l markdown` | warm | 249.186 / 252.687 | 3608.702 / 4046.136 | 2922.287 / 2939.770 |
| `-l markdown` | cold | 2475.524 / 2600.112 | 4155.762 / 4560.619 | not run |

A process that stays, 21 searches without a filter:

| What | File cache | aildb | LanceDB, one processor | LanceDB, every processor |
|---|---|---:|---:|---:|
| a search after the first, in one process | warm | 357.543 / 359.540 | 2799.811 / 2831.534 | 2021.822 / 2036.365 |
| opening the snapshot or the table and reading the query | warm | 21.072 / 21.412 | 1.577 / 1.606 | 4.196 / 4.999 |
| opening the snapshot or the table and reading the query | cold | 24.693 / 25.959 | 12.974 / 13.168 | 16.395 / 16.590 |
| the first search | warm | 421.362 / 423.573 | 2806.150 / 2818.146 | 2020.734 / 2025.362 |
| the first search | cold | 2200.801 / 2207.362 | 3139.512 / 3148.941 | 3061.074 / 3278.101 |

What the figures say, and no more than that:

- The medians of aildb are those of the first run or some less: a
  process a query without a filter, warm, is 4.035, 38.512 and 386.713
  ms at the three sizes, against 4.439, 43.535 and 430.147. The two
  runs differ in the version of aildb, in the compiler and in what else
  the machine did, so the difference is of no one of them.
- A search in a process that stays is still the time of a process a
  query less its start: 35.985 against 38.512 ms at 100,000 and 357.543
  against 386.713 ms at 1,000,000, and the opening is 2.1 and 21.1 ms
  warm.
- Cold, a process a query is 183.248 ms at 100,000 and 2218.820 ms at
  1,000,000, as it was (192.207 and 2227.195).
- Cold, the language filter is again slower than no filter, at every
  size (23.563 against 17.635 ms, 237.073 against 183.248, 2475.524
  against 2218.820), where warm it takes between 0.51 and 0.66 of the
  time. It was
  so in the first run, so it is no accident of a busy machine; why was
  not looked into.

No target of latency is set and nothing is decided from this run
either (the user, 2026-11-29: the measurements, with no latency target
and nothing in the engine). Whether a scan on several threads or an
approximate index is to be tried is open, in the TODO of aildb.

### 2026-11-22, aildb 0.1.0

`make AIL=../ail-packages/build/ail bench PY=~/.cache/aildb-bench/venv/bin/python`
printed [reports/2026-11-22-81ba841.txt](../reports/2026-11-22-81ba841.txt)
on 2026-11-22. Its first lines:

```
aildb-bench: 81ba841
aildb: 467b91bcb6e9070d67b400c00ddbd67366a79ff4 (version 0.1.0), the revision of Ailfile.lock
AIL: ail 0.1.0, revision 9b94a9b, the command that built the programs
LanceDB: lancedb 0.41.0, pyarrow 26.0.1, Python 3.12.13
machine: 12th Gen Intel(R) Core(TM) i7-12700H, 20 processors, 63016 MiB, Linux 7.0.0-44-generic
files: ext4 on /dev/nvme0n1p3
```

The measured processes were bound to processor 2, except in the columns
"every processor". Rounds: 101 warm and 31 cold for aildb, 31 and 15 for
LanceDB, 7 for a process that stays; before every cold round 0 pages of
the files were in memory. **The machine was not left alone**: while the
run went on, which took 73 minutes, other programs were
compiled and tested on it, on other processors. The medians below are
what the report has; a 95th percentile far from its median, as the 556 ms
of a search of aildb in a process at 1,000,000, is to be read with that
in mind; the run of 2026-11-30, above, is the one made again on a
machine that was left alone.

The tables are made from the report by a program, not typed: times in
milliseconds, the median and then the 95th percentile. The report has
the command of every measurement, the times of the parts, the processor
time and the memory.

#### 10,000 records

A process a query, the wall time of the process:

| Search | File cache | aildb | LanceDB, one processor | LanceDB, every processor |
|---|---|---:|---:|---:|
| no filter | warm | 4.439 / 4.560 | 671.398 / 681.139 | 756.197 / 776.579 |
| no filter | cold | 17.899 / 18.797 | 691.221 / 696.842 | 780.102 / 802.343 |
| `-p src/f12` | warm | 0.571 / 0.616 | 672.114 / 679.240 | 761.144 / 776.876 |
| `-p src/f12` | cold | 2.533 / 3.304 | 699.315 / 706.694 | not run |
| `-l markdown` | warm | 2.232 / 2.343 | 672.782 / 687.636 | 756.839 / 783.229 |
| `-l markdown` | cold | 24.217 / 27.283 | 692.866 / 697.386 | not run |

A process that stays, 21 searches without a filter:

| What | File cache | aildb | LanceDB, one processor | LanceDB, every processor |
|---|---|---:|---:|---:|
| a search after the first, in one process | warm | 3.828 / 4.322 | 11.121 / 14.813 | 20.305 / 26.173 |
| opening the snapshot or the table and reading the query | warm | 0.271 / 0.291 | 1.480 / 1.531 | 3.781 / 4.037 |
| opening the snapshot or the table and reading the query | cold | 0.642 / 0.677 | 12.516 / 12.643 | 14.870 / 15.606 |
| the first search | warm | 4.769 / 5.089 | 30.241 / 30.451 | 31.546 / 33.857 |
| the first search | cold | 16.908 / 17.182 | 40.328 / 42.392 | 44.765 / 47.115 |

#### 100,000 records

A process a query, the wall time of the process:

| Search | File cache | aildb | LanceDB, one processor | LanceDB, every processor |
|---|---|---:|---:|---:|
| no filter | warm | 43.535 / 44.531 | 937.970 / 951.829 | 952.076 / 971.298 |
| no filter | cold | 192.207 / 197.967 | 1001.590 / 1012.716 | 1087.401 / 1125.030 |
| `-p src/f12` | warm | 4.831 / 6.827 | 954.178 / 966.692 | 950.516 / 985.142 |
| `-p src/f12` | cold | 14.458 / 15.316 | 1018.171 / 1039.100 | not run |
| `-l markdown` | warm | 25.778 / 28.544 | 981.118 / 1036.018 | 1004.528 / 1030.399 |
| `-l markdown` | cold | 245.772 / 262.422 | 1049.985 / 1060.218 | not run |

A process that stays, 21 searches without a filter:

| What | File cache | aildb | LanceDB, one processor | LanceDB, every processor |
|---|---|---:|---:|---:|
| a search after the first, in one process | warm | 38.974 / 39.644 | 258.455 / 265.733 | 204.552 / 211.200 |
| opening the snapshot or the table and reading the query | warm | 2.267 / 2.332 | 1.416 / 1.480 | 3.684 / 4.748 |
| opening the snapshot or the table and reading the query | cold | 3.041 / 6.701 | 12.354 / 12.396 | 15.091 / 15.454 |
| the first search | warm | 48.735 / 50.149 | 307.863 / 309.477 | 225.175 / 233.413 |
| the first search | cold | 189.530 / 294.013 | 357.362 / 360.218 | 347.934 / 355.433 |

#### 1,000,000 records

A process a query, the wall time of the process:

| Search | File cache | aildb | LanceDB, one processor | LanceDB, every processor |
|---|---|---:|---:|---:|
| no filter | warm | 430.147 / 434.274 | 3494.234 / 3511.044 | 2851.687 / 2895.669 |
| no filter | cold | 2227.195 / 2244.413 | 3876.774 / 3912.447 | 3893.166 / 3956.530 |
| `-p src/f12` | warm | 48.447 / 66.566 | 3516.439 / 3542.183 | 2820.162 / 2843.392 |
| `-p src/f12` | cold | 147.930 / 151.624 | 3883.767 / 3894.606 | not run |
| `-l markdown` | warm | 242.725 / 245.430 | 3720.827 / 3920.656 | 3133.899 / 3181.074 |
| `-l markdown` | cold | 2467.151 / 2546.237 | 4360.963 / 4408.521 | not run |

A process that stays, 21 searches without a filter:

| What | File cache | aildb | LanceDB, one processor | LanceDB, every processor |
|---|---|---:|---:|---:|
| a search after the first, in one process | warm | 382.645 / 556.068 | 2863.495 / 2886.149 | 2103.162 / 2120.864 |
| opening the snapshot or the table and reading the query | warm | 22.816 / 23.624 | 1.442 / 1.513 | 3.953 / 4.631 |
| opening the snapshot or the table and reading the query | cold | 26.201 / 36.833 | 12.368 / 12.477 | 14.733 / 15.540 |
| the first search | warm | 449.566 / 452.432 | 2857.490 / 2894.460 | 2105.911 / 2126.609 |
| the first search | cold | 2226.024 / 2249.676 | 3224.948 / 3243.421 | 3143.944 / 3164.780 |

What the figures say, and no more than that:

- For aildb a search in a process that stays takes about the time of a
  process a query, less its start: 38.974 against 43.535 ms at 100,000
  and 382.645 against 430.147 ms at 1,000,000. The scan is the cost, and
  keeping the snapshot open saves the opening, 2.3 and 22.8 ms warm.
- For LanceDB most of a process a query is the start of the interpreter
  and its libraries: at 10,000 records 671 ms a process against 11 ms a
  search in a process that stays.
- A filter makes a search of aildb shorter by about the share of the
  records it leaves out, warm; cold, the language filter was not faster
  than no filter (245.772 against 192.207 ms at 100,000), which was not
  looked into.
- At 1,000,000 records a search of aildb is 430 ms warm and 2.2 s cold, a
  process a query.

No target of latency is set and nothing was decided from this run (the
user, 2026-11-22: measure only). Whether a scan on several threads or an
approximate index is to be tried is open, in the TODO of aildb.
