# AGENTS.md

This file provides guidance to AI coding agents when working with code in this repository.

## What this is

The measurements of aildb (https://github.com/CristianosLeite/aildb), a vector search engine written in AIL (https://github.com/CristianosLeite/ail). The programs were `bench/` of aildb and left it on 2026-11-22 (user, 2026-11-22), as the benchmarks of AIL are in ail-bench. The `AGENTS.md` of aildb and its `docs/` describe the engine, and its knowledge base (`.agents/knowledge/testing/measurement.md` there) has the decisions about how a query is measured; read them before changing a measurement. This repository has no knowledge base of its own yet: a decision taken here is written in `docs/performance.md` or in this file.

## State

The repository was made on 2026-11-22 by the agent, on the user's machine, and published the same day at the user's word, at https://github.com/CristianosLeite/aildb-bench, public, with `main` pushed as it was. From then on work reaches `main` through a pull request, as in aildb. The figures of the first measurements, of 2026-11-21 at the revision `4a21a3e` of aildb, are in `docs/performance.md` of aildb, made by the programs as they were there.

The version is 0.1.1 (user, 2026-11-22: every package of the family to 0.1.1, with AIL): `Ailfile` says it, and the tag `v0.1.1` is on the merge of the pull request that made it, which asked for AIL 0.1.1 and named aildb 0.1.1. Since 2026-11-29 (the branch `measure-bounds`; the user asked on that day for the measurements of step 13 of aildb's `docs/TODO.md` to go on, with no latency target and nothing in the engine) `Ailfile` asks for AIL 0.2.5 and names aildb 0.2.0, whose hook file has a fifth function, `hooktime`, which `bench/hook.aiw` has too; the version of this package is as it was, the user's to give. `Ailfile.lock` has ail-extensions beside aildb, which aildb names since its `index`. Since 2026-11-30 (the branch `measure-ail-0.2.6`; the user asked for the run of step 13 to be of the current versions) `Ailfile` names aildb 0.2.1 and asks for AIL 0.2.6, and `docs/performance.md` has two runs: that of 2026-11-30, of aildb 0.2.1 built by AIL 0.2.6 on a machine on which nothing else was compiled or tested, and the first, of aildb 0.1.0. No latency target is set and nothing is decided from either.

## How it is built

- It is a package of AIL: `Ailfile` names what is built and the dependency `aildb`, by its address and a version, and `Ailfile.lock` has the revision of that version. `ail build` fetches it into `deps/`, which git ignores.
- `src/aildb.aiw` compiles `aildb:src/main.aiw` with `aildb:src/hook.aiw`, the hooks that do nothing: `build/aildb`, the engine that is measured. `src/times.aiw` compiles the same commands with `bench/hook.aiw`: `build/aildb-times`, which writes the four moments of a search (`hookmark`) and the memory of the process to stderr.
- The programs of `bench/` use the libraries of the engine through `use "aildb:src/lib/<name>.aiw"`, and the tests start programs with `aildb:tests/lib/cmd.aiw`, which finds them in `build/`.
- `make test` is `ail test` and `ail fmt --check`: `tests/bench_stat.aiw` (the percentile and the median) and `tests/bench_tools.aiw` (the generator, the scan, the engine with times and the harness; a memory line is to be there with a number, which may be 0), `tests/bench_hook.aiw` (the number of a line of `/proc/self/status`: a 0 is one, a line that is not there or has no digit is none) and `tests/bench_stay.aiw` (the process that stays prints what `search` prints, with the filters).
- `bench/stay.aiw`, `build/bench-stay`, searches a snapshot it keeps open through `aildb:src/lib/search.aiw`; `bench/lance_query.py` does the same with a table when `LANCE_STAY` is a number above 1. `bench/bench.sh` measures, at each size, a process a query with and without a filter (a prefix and a language, which the generator gives every fourth record), and the process that stays alone and in rounds, warm and cold.
- `make bench PY=<python with lancedb>` runs `bench/bench.sh`; the report, `build/bench/report.txt`, starts with the revisions of this repository, of aildb and of AIL, and has the command of each measurement before its figures.

## Rules

The rules are those of aildb and of the AIL repository.

- All repository text is in English, even when the conversation is in another language.
- AIL sources have the extension `.aiw` and are indented with one tab for each block; `ail fmt` sets it.
- A commit message is `type: subject` (`feat`, `fix`, `test` or `docs`, no scope, lower case, no full stop) and a prose body wrapped at about 70 columns: the problem, what changed and why, how it was verified. No trailers or attribution lines.
- A figure in a document is one that a command of this repository printed; say with which command, on which day, on which hardware and against which revisions of aildb, of this repository and of AIL. Do not edit a figure by hand or carry one over from a run that was not made.
- Nothing of aildb or of AIL is copied here.
