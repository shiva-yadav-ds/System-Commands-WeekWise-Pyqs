# System Commands: weekwise question mapping

The source corpus is **35 official System Commands papers** (quizzes and end-term exams, Jan 2022 to Sep 2026 terms), every SC paper on the paper index, with **594 System Commands questions**. The PDFs keep **584 questions**; **10 repeats** are left out. Original question numbers are kept in every question header (for example `Q241`).

## Syllabus

| Week | Syllabus | Questions |
|---:|---|---:|
| 1 | Introduction to GNU/Linux, the command line, hardware and OS information commands, installed packages, input/output redirection | 51 |
| 2 | Packages and repositories (apt), file types, file permissions in symbolic and numeric mode, environment variables ($HOME, $USER, $PATH) | 31 |
| 3 | Shell variables, prompt strings, hard and soft links and inodes, the root file system, shell shortcuts, slicing output, managing processes, local and remote shell access | 123 |
| 4 | Redirection and pipes, regular expressions and egrep, find and -exec, command line editors (nano, vi, emacs), simple Bash scripts | 131 |
| 5 | How scripts are interpreted, variables and command line arguments, if/else, loops, functions, startup and recurring tasks | 105 |
| 6 | Text processing with awk (statistics, regex, awk as a language) and sed (substitution, placeholders) | 112 |
| 7 | make, packaging utilities (tar, zip, gzip, bzip2, xz), IP addresses, ports, DNS, network diagnostics, scripting log analysis | 23 |
| 8 | RAID, version control with Git: workflow, branches, remotes, pull requests | 8 |
| | **Total** | **584** |

## Assignment rules

- Each question goes to the week of the main concept it tests, not to the exam it came from.
- Week 1: basic file and directory commands, hardware/OS information, I/O redirection (`>`, `>>`, `2>`, `2>&1`). Week 2: apt, file types, permissions and `chmod`, environment variables.
- Week 3: shell and quoting rules, brace expansion and globbing, links and inodes, `head`/`tail`/`cut`/`sort`/`uniq`/`tr`, processes and jobs, `ssh`.
- Week 4: pipes, `tee`, `grep`/`egrep` and regular expressions, `find -exec`, `xargs`, editors. Week 5: scripts, arguments, conditions, exit status, loops, functions, `cron`.
- Week 6: `awk` and `sed`. Week 7: packaging, networking and log analysis. Week 8: RAID and Git.
- All sub-questions of one comprehension block stay in the same week, and the shared text is printed once, before the first of them.
- Questions, options, code, outputs and answer keys are copied from the official papers. Nothing is reworded; only page layout changes.

## Order inside a week

Newest exam first. Each exam heading gives the exam date (for example `2025 Apr13 ET`) or, where the date is not known, the term (for example `2023 Jan-Term Quiz-2`). Inside an exam, questions follow the original question numbers.

## Source papers

| Exam heading | Paper id | SC questions | Kept |
|---|---|---:|---:|
| 2026 Nov15 Quiz-1 | 2026-Sep_q1 | 17 | 17 |
| 2026 Sept13 ET | 2026-May_fn | 23 | 23 |
| 2026 July19 Quiz-1 | 2026-May_q1 | 16 | 16 |
| 2026 May10 ET | 2026-Jan_fn | 20 | 20 |
| 2026 Mar15 Quiz-1 | 2026-Jan_q1 | 16 | 16 |
| 2025 Dec21 ET | 2025-Sep_fn | 20 | 20 |
| 2025 Oct26 Quiz-1 | 2025-Sep_q1 | 16 | 16 |
| 2025 Aug31 ET | 2025-May_fn | 20 | 20 |
| 2025 July13 Quiz-1 | 2025-May_q1 | 16 | 16 |
| 2025 Apr13 ET | 2025-Jan_fn | 16 | 16 |
| 2025 Feb23 Quiz-1 | 2025-Jan_q1 | 15 | 15 |
| 2024 Dec22 ET | 2024-Sep_fn | 15 | 15 |
| 2024 Oct27 Quiz-1 | 2024-Sep_q1 | 15 | 15 |
| 2024 July07 Quiz-1 | 2024-May_q1 | 15 | 12 |
| 2024 Apr28 ET | 2024-Jan_fn | 15 | 15 |
| 2024 Mar24 Quiz-2 | 2024-Jan_q2 | 14 | 14 |
| 2024 Feb25 Quiz-1 | 2024-Jan_q1 | 16 | 16 |
| 2023 Dec24 ET | 2023-Sep_fn | 15 | 15 |
| 2023 Dec03 Quiz-2 | 2023-Sep_q2 | 17 | 17 |
| 2023 Oct29 Quiz-1 | 2023-Sep_q1 | 15 | 15 |
| 2023 Sept03 ET | 2023-May_fn | 15 | 13 |
| 2023 Aug06 Quiz-2 | 2023-May_q2 | 17 | 17 |
| 2023 July16 Quiz-1 | 2023-May_q1 | 15 | 15 |
| 2023 Apr30 ET | 2023-Jan_fn | 15 | 15 |
| 2023 Jan-Term Quiz-2 | 2023-Jan_q2 | 15 | 15 |
| 2023 Feb26 Quiz-1 | 2023-Jan_q1 | 15 | 15 |
| 2022 Dec11 ET | 2022-Sep_fn | 15 | 14 |
| 2022 Sep-Term Quiz-2 | 2022-Sep_q2 | 15 | 15 |
| 2022 Oct16 Quiz-1 | 2022-Sep_q1 | 17 | 17 |
| 2022 Aug07 ET | 2022-May_fn | 20 | 20 |
| 2022 July10 Quiz-2 | 2022-May_q2 | 18 | 18 |
| 2022 Jun05 Quiz-1 | 2022-May_q1 | 20 | 20 |
| 2022 Apr03 ET | 2022-Jan_fn | 25 | 24 |
| 2022 Jan-Term Quiz-2 | 2022-Jan_q2 | 20 | 18 |
| 2022 Jan-Term Quiz-1 | 2022-Jan_q1 | 20 | 19 |

## Repeats left out

A repeat has the same stem, data and options (sometimes reordered) and the same correct answer. The newest copy is kept.

| Week | Left out | Kept copy |
|---:|---|---|
| 1 | 2022 Jan-Term Quiz-1 Q168 | 2022 Apr03 ET Q355 |
| 3 | 2022 Dec11 ET Q165 | 2023 Feb26 Quiz-1 Q246 |
| 3 | 2024 July07 Quiz-1 Q164 | 2024 Oct27 Quiz-1 Q143 |
| 3 | 2024 July07 Quiz-1 Q165 | 2024 Oct27 Quiz-1 Q144 |
| 4 | 2022 Apr03 ET Q359 | 2022 Jun05 Quiz-1 Q263 |
| 4 | 2023 Sept03 ET Q228 | 2023 Dec24 ET Q282 |
| 4 | 2024 July07 Quiz-1 Q162 | 2024 Oct27 Quiz-1 Q136 |
| 6 | 2022 Jan-Term Quiz-2 Q208 | 2022 Apr03 ET Q357 |
| 6 | 2023 Sept03 ET Q230 | 2024 Apr28 ET Q306 |
| 7 | 2022 Jan-Term Quiz-2 Q199 | 2023 Jan-Term Quiz-2 Q238 |
