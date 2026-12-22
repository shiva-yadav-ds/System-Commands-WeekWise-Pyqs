# System Commands: weekwise question mapping

The questions come from **48 official System Commands papers** (quizzes and end-term exams, Jan 2022 to Sep 2026 terms) with **827 questions**. The PDFs keep **779 questions**; **48 repeats** are left out. Original question numbers are kept in every question header (for example `Q241`).

## PYQ audit — 22 December 2026

Every question was compared again with the official papers.

- **Missing papers:** the 13 afternoon (AN) end-term papers of 2022 to 2026 were not on the site. They are now included, which adds 204 questions.
- **Repeats:** 9 questions already on the site are now shown as the newer copy of the same question.
- **Answers:** the key printed in the paper is always shown and none was changed. Where the printed code or data does not agree with it, a short "Source note" below the key says so.
- **Headings:** end-term headings now say FN (morning) or AN (afternoon).

## Syllabus

| Week | Syllabus | Questions |
|---:|---|---:|
| 1 | Introduction to GNU/Linux, the command line, hardware and OS information commands, installed packages, input/output redirection | 61 |
| 2 | Packages and repositories (apt), file types, file permissions in symbolic and numeric mode, environment variables ($HOME, $USER, $PATH) | 38 |
| 3 | Shell variables, prompt strings, hard and soft links and inodes, the root file system, shell shortcuts, slicing output, managing processes, local and remote shell access | 146 |
| 4 | Redirection and pipes, regular expressions and egrep, find and -exec, command line editors (nano, vi, emacs), simple Bash scripts | 173 |
| 5 | How scripts are interpreted, variables and command line arguments, if/else, loops, functions, startup and recurring tasks | 149 |
| 6 | Text processing with awk (statistics, regex, awk as a language) and sed (substitution, placeholders) | 164 |
| 7 | make, packaging utilities (tar, zip, gzip, bzip2, xz), IP addresses, ports, DNS, network diagnostics, scripting log analysis | 33 |
| 8 | RAID, version control with Git: workflow, branches, remotes, pull requests | 15 |
| | **Total** | **779** |

## Assignment rules

- Each question goes to the week of the main concept it tests, not to the exam it came from.
- Week 1: basic file and directory commands, hardware/OS information, I/O redirection (`>`, `>>`, `2>`, `2>&1`). Week 2: apt, file types, permissions and `chmod`, environment variables.
- Week 3: shell and quoting rules, brace expansion and globbing, links and inodes, `head`/`tail`/`cut`/`sort`/`uniq`/`tr`, processes and jobs, `ssh`.
- Week 4: pipes, `tee`, `grep`/`egrep` and regular expressions, `find -exec`, `xargs`, editors. Week 5: scripts, arguments, conditions, exit status, loops, functions, `cron`.
- Week 6: `awk` and `sed`. Week 7: packaging, networking and log analysis. Week 8: RAID and Git.
- All sub-questions of one comprehension block stay in the same week, and the shared text is printed once, before the first of them.
- Questions, options, code, outputs and answer keys are copied from the official papers. Nothing is reworded; only page layout changes.

## Order inside a week

Newest exam first. Each exam heading gives the exam date (for example `2025 Aug31 ET (AN)`) or, where the date is not known, the term (for example `2023 Jan-Term Quiz-2`). Inside an exam, questions follow the original question numbers.

## Source papers

| Exam heading | Paper id | SC questions | Kept |
|---|---|---:|---:|
| 2026 Nov15 Quiz-1 | 2026-Sep_q1 | 17 | 17 |
| 2026 Sept13 ET (AN) | 2026-May_an | 23 | 23 |
| 2026 Sept13 ET (FN) | 2026-May_fn | 23 | 23 |
| 2026 July19 Quiz-1 | 2026-May_q1 | 16 | 16 |
| 2026 May10 ET (AN) | 2026-Jan_an | 20 | 20 |
| 2026 May10 ET (FN) | 2026-Jan_fn | 20 | 20 |
| 2026 Mar15 Quiz-1 | 2026-Jan_q1 | 16 | 16 |
| 2025 Dec21 ET (AN) | 2025-Sep_an | 20 | 20 |
| 2025 Dec21 ET (FN) | 2025-Sep_fn | 20 | 20 |
| 2025 Oct26 Quiz-1 | 2025-Sep_q1 | 16 | 16 |
| 2025 Aug31 ET (AN) | 2025-May_an | 20 | 20 |
| 2025 Aug31 ET (FN) | 2025-May_fn | 20 | 20 |
| 2025 July13 Quiz-1 | 2025-May_q1 | 16 | 16 |
| 2025 Apr13 ET (FN) | 2025-Jan_fn | 16 | 16 |
| 2025 Feb23 Quiz-1 | 2025-Jan_q1 | 15 | 15 |
| 2024 Dec22 ET (AN) | 2024-Sep_an | 15 | 11 |
| 2024 Dec22 ET (FN) | 2024-Sep_fn | 15 | 15 |
| 2024 Oct27 Quiz-1 | 2024-Sep_q1 | 15 | 15 |
| 2024 Sept01 ET (AN) | 2024-May_an | 15 | 15 |
| 2024 July07 Quiz-1 | 2024-May_q1 | 15 | 12 |
| 2024 Apr28 ET (AN) | 2024-Jan_an | 15 | 13 |
| 2024 Apr28 ET (FN) | 2024-Jan_fn | 15 | 15 |
| 2024 Mar24 Quiz-2 | 2024-Jan_q2 | 14 | 14 |
| 2024 Feb25 Quiz-1 | 2024-Jan_q1 | 16 | 16 |
| 2023 Dec24 ET (AN) | 2023-Sep_an | 15 | 12 |
| 2023 Dec24 ET (FN) | 2023-Sep_fn | 15 | 14 |
| 2023 Dec03 Quiz-2 | 2023-Sep_q2 | 17 | 17 |
| 2023 Oct29 Quiz-1 | 2023-Sep_q1 | 15 | 15 |
| 2023 Sept03 ET (AN) | 2023-May_an | 15 | 13 |
| 2023 Sept03 ET (FN) | 2023-May_fn | 15 | 12 |
| 2023 Aug06 Quiz-2 | 2023-May_q2 | 17 | 16 |
| 2023 July16 Quiz-1 | 2023-May_q1 | 15 | 15 |
| 2023 Apr30 ET (AN) | 2023-Jan_an | 15 | 15 |
| 2023 Apr30 ET (FN) | 2023-Jan_fn | 15 | 15 |
| 2023 Jan-Term Quiz-2 | 2023-Jan_q2 | 15 | 15 |
| 2023 Feb26 Quiz-1 | 2023-Jan_q1 | 15 | 15 |
| 2022 Dec11 ET (AN) | 2022-Sep_an | 15 | 8 |
| 2022 Dec11 ET (FN) | 2022-Sep_fn | 15 | 12 |
| 2022 Sep-Term Quiz-2 | 2022-Sep_q2 | 15 | 15 |
| 2022 Oct16 Quiz-1 | 2022-Sep_q1 | 17 | 15 |
| 2022 Aug07 ET (AN) | 2022-May_an | 20 | 20 |
| 2022 Aug07 ET (FN) | 2022-May_fn | 20 | 20 |
| 2022 July10 Quiz-2 | 2022-May_q2 | 18 | 17 |
| 2022 Jun05 Quiz-1 | 2022-May_q1 | 20 | 19 |
| 2022 Apr03 ET (AN) | 2022-Jan_an | 25 | 14 |
| 2022 Apr03 ET (FN) | 2022-Jan_fn | 25 | 24 |
| 2022 Jan-Term Quiz-2 | 2022-Jan_q2 | 20 | 18 |
| 2022 Jan-Term Quiz-1 | 2022-Jan_q1 | 20 | 19 |

## Week 1 questions

| Exam | Question | PDF pages |
|---|---:|---|
| 2026 Nov15 Quiz-1 | 2 | 1 |
| 2026 Nov15 Quiz-1 | 13 | 2 |
| 2026 Nov15 Quiz-1 | 16 | 3 |
| 2026 Sept13 ET (AN) | 8 | 4 |
| 2026 Sept13 ET (FN) | 23 | 5 |
| 2026 July19 Quiz-1 | 9 | 6 |
| 2026 July19 Quiz-1 | 16 | 7, 8 |
| 2026 July19 Quiz-1 | 17 | 9 |
| 2026 May10 ET (AN) | 10 | 10 |
| 2026 Mar15 Quiz-1 | 9 | 11 |
| 2026 Mar15 Quiz-1 | 16 | 11, 12, 13 |
| 2026 Mar15 Quiz-1 | 17 | 13, 14 |
| 2025 Dec21 ET (FN) | 5 | 15 |
| 2025 Oct26 Quiz-1 | 135 | 16 |
| 2025 Oct26 Quiz-1 | 136 | 16 |
| 2025 Oct26 Quiz-1 | 144 | 17, 18 |
| 2025 Oct26 Quiz-1 | 145 | 19 |
| 2025 July13 Quiz-1 | 232 | 20 |
| 2025 July13 Quiz-1 | 238 | 20 |
| 2025 July13 Quiz-1 | 239 | 20 |
| 2025 Apr13 ET (FN) | 35 | 21 |
| 2025 Feb23 Quiz-1 | 241 | 22 |
| 2025 Feb23 Quiz-1 | 246 | 23 |
| 2024 Oct27 Quiz-1 | 134 | 24 |
| 2024 Sept01 ET (AN) | 400 | 25 |
| 2024 July07 Quiz-1 | 159 | 26 |
| 2024 July07 Quiz-1 | 170 | 26 |
| 2023 Dec03 Quiz-2 | 239 | 27 |
| 2023 Oct29 Quiz-1 | 230 | 28 |
| 2023 Oct29 Quiz-1 | 234 | 28 |
| 2023 Sept03 ET (AN) | 239 | 29, 30 |
| 2023 Aug06 Quiz-2 | 230 | 31 |
| 2023 July16 Quiz-1 | 236 | 32 |
| 2023 Apr30 ET (AN) | 240 | 33, 34 |
| 2023 Apr30 ET (FN) | 239 | 35, 36 |
| 2023 Feb26 Quiz-1 | 244 | 37 |
| 2023 Feb26 Quiz-1 | 245 | 37 |
| 2023 Feb26 Quiz-1 | 248 | 38 |
| 2023 Feb26 Quiz-1 | 257 | 38 |
| 2022 Dec11 ET (AN) | 164 | 39 |
| 2022 Dec11 ET (FN) | 164 | 40 |
| 2022 Oct16 Quiz-1 | 246 | 41 |
| 2022 Aug07 ET (AN) | 449 | 42 |
| 2022 Aug07 ET (FN) | 347 | 43 |
| 2022 Jun05 Quiz-1 | 259 | 44 |
| 2022 Jun05 Quiz-1 | 261 | 44 |
| 2022 Jun05 Quiz-1 | 265 | 45, 46 |
| 2022 Jun05 Quiz-1 | 268 | 47 |
| 2022 Jun05 Quiz-1 | 277 | 48 |
| 2022 Jun05 Quiz-1 | 278 | 48 |
| 2022 Apr03 ET (AN) | 405 | 49, 50 |
| 2022 Apr03 ET (AN) | 410 | 50 |
| 2022 Apr03 ET (AN) | 417 | 50 |
| 2022 Apr03 ET (FN) | 355 | 51, 52 |
| 2022 Apr03 ET (FN) | 360 | 52 |
| 2022 Apr03 ET (FN) | 367 | 52 |
| 2022 Jan-Term Quiz-2 | 192 | 53 |
| 2022 Jan-Term Quiz-1 | 152 | 54 |
| 2022 Jan-Term Quiz-1 | 154 | 54 |
| 2022 Jan-Term Quiz-1 | 155 | 55 |
| 2022 Jan-Term Quiz-1 | 158 | 55 |

## Week 2 questions

| Exam | Question | PDF pages |
|---|---:|---|
| 2026 Nov15 Quiz-1 | 4 | 1 |
| 2026 Sept13 ET (AN) | 2 | 2 |
| 2026 Sept13 ET (AN) | 19 | 2 |
| 2026 Sept13 ET (AN) | 20 | 2 |
| 2026 Sept13 ET (FN) | 2 | 3 |
| 2026 Sept13 ET (FN) | 21 | 3 |
| 2026 July19 Quiz-1 | 3 | 4 |
| 2026 Mar15 Quiz-1 | 3 | 5 |
| 2025 Dec21 ET (AN) | 13 | 6 |
| 2025 Oct26 Quiz-1 | 131 | 7 |
| 2025 Aug31 ET (AN) | 379 | 8 |
| 2025 Aug31 ET (FN) | 349 | 9 |
| 2025 Aug31 ET (FN) | 351 | 9 |
| 2025 July13 Quiz-1 | 241 | 10, 11 |
| 2025 July13 Quiz-1 | 242 | 11 |
| 2025 Apr13 ET (FN) | 31 | 12 |
| 2025 Feb23 Quiz-1 | 244 | 13 |
| 2025 Feb23 Quiz-1 | 251 | 13 |
| 2025 Feb23 Quiz-1 | 252 | 14 |
| 2025 Feb23 Quiz-1 | 253 | 14 |
| 2025 Feb23 Quiz-1 | 254 | 14 |
| 2025 Feb23 Quiz-1 | 255 | 15 |
| 2024 Oct27 Quiz-1 | 145 | 16, 17 |
| 2024 Apr28 ET (AN) | 398 | 18 |
| 2024 Apr28 ET (FN) | 295 | 19 |
| 2024 Apr28 ET (FN) | 297 | 19 |
| 2024 Feb25 Quiz-1 | 241 | 20 |
| 2024 Feb25 Quiz-1 | 242 | 20 |
| 2024 Feb25 Quiz-1 | 252 | 21 |
| 2024 Feb25 Quiz-1 | 253 | 21 |
| 2024 Feb25 Quiz-1 | 254 | 21 |
| 2023 Feb26 Quiz-1 | 254 | 22 |
| 2022 Aug07 ET (AN) | 462 | 23 |
| 2022 Aug07 ET (FN) | 355 | 24 |
| 2022 Aug07 ET (FN) | 357 | 24 |
| 2022 Jun05 Quiz-1 | 274 | 25 |
| 2022 Jan-Term Quiz-1 | 159 | 26 |
| 2022 Jan-Term Quiz-1 | 167 | 27 |

## Week 3 questions

| Exam | Question | PDF pages |
|---|---:|---|
| 2026 Nov15 Quiz-1 | 3 | 1 |
| 2026 Nov15 Quiz-1 | 9 | 2 |
| 2026 Nov15 Quiz-1 | 10 | 2 |
| 2026 Nov15 Quiz-1 | 14 | 3 |
| 2026 Nov15 Quiz-1 | 15 | 4 |
| 2026 Sept13 ET (AN) | 3 | 5 |
| 2026 Sept13 ET (AN) | 9 | 5 |
| 2026 Sept13 ET (AN) | 10 | 6 |
| 2026 Sept13 ET (AN) | 21 | 6, 7 |
| 2026 Sept13 ET (FN) | 3 | 8 |
| 2026 Sept13 ET (FN) | 5 | 9 |
| 2026 Sept13 ET (FN) | 9 | 9 |
| 2026 Sept13 ET (FN) | 22 | 10 |
| 2026 July19 Quiz-1 | 2 | 11 |
| 2026 July19 Quiz-1 | 6 | 12 |
| 2026 July19 Quiz-1 | 7 | 13 |
| 2026 July19 Quiz-1 | 11 | 13 |
| 2026 May10 ET (AN) | 2 | 14 |
| 2026 May10 ET (FN) | 3 | 15 |
| 2026 May10 ET (FN) | 16 | 15 |
| 2026 Mar15 Quiz-1 | 2 | 16 |
| 2026 Mar15 Quiz-1 | 6 | 16 |
| 2026 Mar15 Quiz-1 | 7 | 17 |
| 2026 Mar15 Quiz-1 | 14 | 17 |
| 2025 Dec21 ET (AN) | 7 | 18 |
| 2025 Dec21 ET (AN) | 12 | 18 |
| 2025 Dec21 ET (FN) | 3 | 19 |
| 2025 Dec21 ET (FN) | 7 | 20 |
| 2025 Dec21 ET (FN) | 20 | 20 |
| 2025 Oct26 Quiz-1 | 130 | 21 |
| 2025 Oct26 Quiz-1 | 132 | 21 |
| 2025 Oct26 Quiz-1 | 142 | 21 |
| 2025 Aug31 ET (AN) | 388 | 22 |
| 2025 Aug31 ET (FN) | 338 | 23 |
| 2025 Aug31 ET (FN) | 339 | 23 |
| 2025 July13 Quiz-1 | 227 | 24 |
| 2025 July13 Quiz-1 | 228 | 24 |
| 2025 Apr13 ET (FN) | 39 | 25 |
| 2025 Apr13 ET (FN) | 40 | 25 |
| 2025 Feb23 Quiz-1 | 242 | 26 |
| 2025 Feb23 Quiz-1 | 243 | 26 |
| 2025 Feb23 Quiz-1 | 249 | 27 |
| 2024 Dec22 ET (AN) | 429 | 28 |
| 2024 Dec22 ET (FN) | 306 | 29 |
| 2024 Dec22 ET (FN) | 310 | 29 |
| 2024 Oct27 Quiz-1 | 135 | 30 |
| 2024 Oct27 Quiz-1 | 138 | 31, 32 |
| 2024 Oct27 Quiz-1 | 140 | 32 |
| 2024 Oct27 Quiz-1 | 142 | 32 |
| 2024 Oct27 Quiz-1 | 143 | 33 |
| 2024 Oct27 Quiz-1 | 144 | 33 |
| 2024 Sept01 ET (AN) | 401 | 34, 35 |
| 2024 Sept01 ET (AN) | 410 | 36 |
| 2024 July07 Quiz-1 | 160 | 37, 38, 39 |
| 2024 July07 Quiz-1 | 161 | 39 |
| 2024 July07 Quiz-1 | 163 | 39 |
| 2024 July07 Quiz-1 | 166 | 40, 41, 42 |
| 2024 July07 Quiz-1 | 167 | 42 |
| 2024 Apr28 ET (AN) | 393 | 43 |
| 2024 Apr28 ET (AN) | 405 | 44 |
| 2024 Apr28 ET (FN) | 292 | 45 |
| 2024 Apr28 ET (FN) | 301 | 46 |
| 2024 Mar24 Quiz-2 | 252 | 47 |
| 2024 Mar24 Quiz-2 | 254 | 48 |
| 2024 Feb25 Quiz-1 | 243 | 49, 50, 51 |
| 2024 Feb25 Quiz-1 | 244 | 51 |
| 2024 Feb25 Quiz-1 | 249 | 51 |
| 2024 Feb25 Quiz-1 | 250 | 52 |
| 2023 Dec24 ET (AN) | 216 | 53 |
| 2023 Dec24 ET (FN) | 272 | 54, 55, 56 |
| 2023 Dec24 ET (FN) | 279 | 56, 57 |
| 2023 Dec03 Quiz-2 | 240 | 58 |
| 2023 Dec03 Quiz-2 | 241 | 58 |
| 2023 Dec03 Quiz-2 | 242 | 59 |
| 2023 Dec03 Quiz-2 | 243 | 59 |
| 2023 Dec03 Quiz-2 | 244 | 59 |
| 2023 Dec03 Quiz-2 | 254 | 59 |
| 2023 Oct29 Quiz-1 | 223 | 60, 61 |
| 2023 Oct29 Quiz-1 | 226 | 61 |
| 2023 Oct29 Quiz-1 | 228 | 61 |
| 2023 Oct29 Quiz-1 | 233 | 62 |
| 2023 Oct29 Quiz-1 | 235 | 62 |
| 2023 Oct29 Quiz-1 | 237 | 63 |
| 2023 Sept03 ET (AN) | 236 | 64, 65 |
| 2023 Sept03 ET (AN) | 238 | 65 |
| 2023 Sept03 ET (AN) | 241 | 66 |
| 2023 Sept03 ET (FN) | 220 | 67 |
| 2023 Sept03 ET (FN) | 226 | 67 |
| 2023 Sept03 ET (FN) | 231 | 68 |
| 2023 Aug06 Quiz-2 | 231 | 69 |
| 2023 Aug06 Quiz-2 | 232 | 69 |
| 2023 Aug06 Quiz-2 | 233 | 70 |
| 2023 Aug06 Quiz-2 | 234 | 70 |
| 2023 Aug06 Quiz-2 | 235 | 70 |
| 2023 Aug06 Quiz-2 | 246 | 70 |
| 2023 July16 Quiz-1 | 237 | 71, 72, 73 |
| 2023 July16 Quiz-1 | 238 | 73 |
| 2023 July16 Quiz-1 | 239 | 74 |
| 2023 July16 Quiz-1 | 246 | 75 |
| 2023 July16 Quiz-1 | 248 | 76, 77, 78, 79 |
| 2023 July16 Quiz-1 | 249 | 79 |
| 2023 Feb26 Quiz-1 | 243 | 80 |
| 2023 Feb26 Quiz-1 | 246 | 80 |
| 2023 Feb26 Quiz-1 | 247 | 80 |
| 2022 Sep-Term Quiz-2 | 273 | 81, 82 |
| 2022 Oct16 Quiz-1 | 240 | 83 |
| 2022 Oct16 Quiz-1 | 241 | 83 |
| 2022 Oct16 Quiz-1 | 244 | 84 |
| 2022 Oct16 Quiz-1 | 250 | 85 |
| 2022 Oct16 Quiz-1 | 251 | 86 |
| 2022 Oct16 Quiz-1 | 252 | 86 |
| 2022 Oct16 Quiz-1 | 253 | 87 |
| 2022 Oct16 Quiz-1 | 254 | 87 |
| 2022 Aug07 ET (AN) | 455 | 88 |
| 2022 Aug07 ET (AN) | 457 | 88 |
| 2022 Aug07 ET (AN) | 458 | 89 |
| 2022 Aug07 ET (AN) | 459 | 89 |
| 2022 Aug07 ET (FN) | 349 | 90 |
| 2022 Aug07 ET (FN) | 353 | 90 |
| 2022 Aug07 ET (FN) | 354 | 91 |
| 2022 Aug07 ET (FN) | 358 | 91 |
| 2022 Aug07 ET (FN) | 359 | 92 |
| 2022 July10 Quiz-2 | 253 | 93 |
| 2022 July10 Quiz-2 | 254 | 94 |
| 2022 Jun05 Quiz-1 | 260 | 95 |
| 2022 Jun05 Quiz-1 | 269 | 96 |
| 2022 Jun05 Quiz-1 | 270 | 97 |
| 2022 Jun05 Quiz-1 | 271 | 97 |
| 2022 Jun05 Quiz-1 | 272 | 98 |
| 2022 Jun05 Quiz-1 | 275 | 98 |
| 2022 Jun05 Quiz-1 | 276 | 99 |
| 2022 Apr03 ET (AN) | 418 | 100 |
| 2022 Apr03 ET (AN) | 419 | 101, 102 |
| 2022 Apr03 ET (AN) | 420 | 102 |
| 2022 Apr03 ET (FN) | 368 | 103 |
| 2022 Apr03 ET (FN) | 369 | 104, 105 |
| 2022 Apr03 ET (FN) | 370 | 105 |
| 2022 Jan-Term Quiz-1 | 156 | 106 |
| 2022 Jan-Term Quiz-1 | 160 | 107 |
| 2022 Jan-Term Quiz-1 | 161 | 107 |
| 2022 Jan-Term Quiz-1 | 162 | 108 |
| 2022 Jan-Term Quiz-1 | 163 | 109 |
| 2022 Jan-Term Quiz-1 | 164 | 110 |
| 2022 Jan-Term Quiz-1 | 169 | 110 |
| 2022 Jan-Term Quiz-1 | 170 | 111 |
| 2022 Jan-Term Quiz-1 | 171 | 111 |

## Week 4 questions

| Exam | Question | PDF pages |
|---|---:|---|
| 2026 Nov15 Quiz-1 | 6 | 1 |
| 2026 Nov15 Quiz-1 | 11 | 2 |
| 2026 Nov15 Quiz-1 | 12 | 3 |
| 2026 Nov15 Quiz-1 | 17 | 4 |
| 2026 Nov15 Quiz-1 | 18 | 5 |
| 2026 Sept13 ET (AN) | 12 | 6 |
| 2026 Sept13 ET (AN) | 13 | 6 |
| 2026 Sept13 ET (AN) | 14 | 7 |
| 2026 Sept13 ET (FN) | 4 | 8 |
| 2026 Sept13 ET (FN) | 12 | 9 |
| 2026 Sept13 ET (FN) | 18 | 9 |
| 2026 July19 Quiz-1 | 4 | 10 |
| 2026 July19 Quiz-1 | 5 | 11 |
| 2026 July19 Quiz-1 | 8 | 12 |
| 2026 July19 Quiz-1 | 14 | 13 |
| 2026 July19 Quiz-1 | 15 | 14 |
| 2026 May10 ET (AN) | 5 | 15 |
| 2026 May10 ET (AN) | 6 | 15 |
| 2026 May10 ET (AN) | 9 | 15 |
| 2026 May10 ET (AN) | 13 | 16 |
| 2026 May10 ET (FN) | 11 | 17 |
| 2026 May10 ET (FN) | 17 | 17 |
| 2026 Mar15 Quiz-1 | 4 | 18 |
| 2026 Mar15 Quiz-1 | 5 | 19 |
| 2026 Mar15 Quiz-1 | 8 | 20 |
| 2026 Mar15 Quiz-1 | 11 | 21 |
| 2026 Mar15 Quiz-1 | 15 | 21 |
| 2025 Dec21 ET (AN) | 2 | 22 |
| 2025 Dec21 ET (AN) | 3 | 23 |
| 2025 Dec21 ET (AN) | 4 | 24 |
| 2025 Dec21 ET (AN) | 5 | 24 |
| 2025 Dec21 ET (AN) | 8 | 25 |
| 2025 Dec21 ET (AN) | 9 | 26 |
| 2025 Dec21 ET (AN) | 10 | 27, 28 |
| 2025 Dec21 ET (FN) | 8 | 29 |
| 2025 Dec21 ET (FN) | 10 | 30 |
| 2025 Dec21 ET (FN) | 12 | 31 |
| 2025 Oct26 Quiz-1 | 134 | 32, 33 |
| 2025 Oct26 Quiz-1 | 137 | 33 |
| 2025 Oct26 Quiz-1 | 138 | 34 |
| 2025 Oct26 Quiz-1 | 140 | 35 |
| 2025 Oct26 Quiz-1 | 143 | 36 |
| 2025 Aug31 ET (AN) | 376 | 37 |
| 2025 Aug31 ET (AN) | 378 | 37 |
| 2025 Aug31 ET (AN) | 380 | 37 |
| 2025 Aug31 ET (AN) | 387 | 38, 39, 40, 41 |
| 2025 Aug31 ET (AN) | 390 | 42 |
| 2025 Aug31 ET (FN) | 340 | 43 |
| 2025 Aug31 ET (FN) | 342 | 44 |
| 2025 Aug31 ET (FN) | 343 | 44 |
| 2025 Aug31 ET (FN) | 344 | 45 |
| 2025 Aug31 ET (FN) | 356 | 45 |
| 2025 July13 Quiz-1 | 231 | 46, 47 |
| 2025 July13 Quiz-1 | 234 | 48 |
| 2025 July13 Quiz-1 | 235 | 48 |
| 2025 July13 Quiz-1 | 236 | 48 |
| 2025 July13 Quiz-1 | 237 | 49 |
| 2025 July13 Quiz-1 | 240 | 49 |
| 2025 Apr13 ET (FN) | 29 | 50 |
| 2025 Apr13 ET (FN) | 33 | 50 |
| 2025 Apr13 ET (FN) | 34 | 50 |
| 2025 Feb23 Quiz-1 | 247 | 51 |
| 2025 Feb23 Quiz-1 | 248 | 52 |
| 2025 Feb23 Quiz-1 | 250 | 53 |
| 2024 Dec22 ET (AN) | 431 | 54 |
| 2024 Dec22 ET (AN) | 433 | 54 |
| 2024 Dec22 ET (AN) | 436 | 55 |
| 2024 Dec22 ET (AN) | 440 | 55 |
| 2024 Dec22 ET (FN) | 309 | 56 |
| 2024 Dec22 ET (FN) | 312 | 56 |
| 2024 Dec22 ET (FN) | 316 | 57 |
| 2024 Oct27 Quiz-1 | 136 | 58, 59 |
| 2024 Oct27 Quiz-1 | 137 | 59 |
| 2024 Oct27 Quiz-1 | 139 | 60 |
| 2024 Oct27 Quiz-1 | 141 | 61 |
| 2024 Oct27 Quiz-1 | 147 | 62 |
| 2024 Oct27 Quiz-1 | 148 | 62 |
| 2024 Sept01 ET (AN) | 405 | 63 |
| 2024 Sept01 ET (AN) | 409 | 64 |
| 2024 Sept01 ET (AN) | 411 | 65 |
| 2024 July07 Quiz-1 | 169 | 66 |
| 2024 July07 Quiz-1 | 171 | 67 |
| 2024 July07 Quiz-1 | 172 | 68 |
| 2024 July07 Quiz-1 | 173 | 69 |
| 2024 Apr28 ET (AN) | 402 | 70 |
| 2024 Apr28 ET (FN) | 305 | 71 |
| 2024 Mar24 Quiz-2 | 247 | 72 |
| 2024 Mar24 Quiz-2 | 248 | 73 |
| 2024 Mar24 Quiz-2 | 250 | 74 |
| 2024 Mar24 Quiz-2 | 256 | 75 |
| 2024 Feb25 Quiz-1 | 240 | 76 |
| 2024 Feb25 Quiz-1 | 246 | 77 |
| 2024 Feb25 Quiz-1 | 247 | 78 |
| 2024 Feb25 Quiz-1 | 251 | 79 |
| 2023 Dec24 ET (AN) | 214 | 80 |
| 2023 Dec24 ET (AN) | 217 | 81, 82 |
| 2023 Dec24 ET (AN) | 219 | 83 |
| 2023 Dec24 ET (AN) | 220 | 84, 85 |
| 2023 Dec24 ET (AN) | 221 | 86 |
| 2023 Dec24 ET (AN) | 228 | 87 |
| 2023 Dec24 ET (FN) | 274 | 88, 89 |
| 2023 Dec24 ET (FN) | 276 | 89, 90 |
| 2023 Dec24 ET (FN) | 277 | 90, 91 |
| 2023 Dec24 ET (FN) | 282 | 92, 93 |
| 2023 Dec24 ET (FN) | 285 | 93 |
| 2023 Dec24 ET (FN) | 286 | 93 |
| 2023 Dec03 Quiz-2 | 250 | 94 |
| 2023 Dec03 Quiz-2 | 255 | 94, 95 |
| 2023 Oct29 Quiz-1 | 224 | 96, 97 |
| 2023 Oct29 Quiz-1 | 225 | 97 |
| 2023 Oct29 Quiz-1 | 231 | 98, 99 |
| 2023 Sept03 ET (AN) | 240 | 100 |
| 2023 Sept03 ET (AN) | 242 | 101 |
| 2023 Sept03 ET (FN) | 221 | 102, 103 |
| 2023 Sept03 ET (FN) | 227 | 103 |
| 2023 Aug06 Quiz-2 | 238 | 104 |
| 2023 July16 Quiz-1 | 240 | 105 |
| 2023 July16 Quiz-1 | 241 | 106, 107, 108, 109 |
| 2023 July16 Quiz-1 | 243 | 109 |
| 2023 July16 Quiz-1 | 244 | 109, 110 |
| 2023 July16 Quiz-1 | 245 | 111, 112, 113 |
| 2023 July16 Quiz-1 | 250 | 113, 114, 115 |
| 2023 Apr30 ET (AN) | 247 | 116 |
| 2023 Apr30 ET (AN) | 248 | 116 |
| 2023 Apr30 ET (AN) | 251 | 117 |
| 2023 Apr30 ET (FN) | 243 | 118 |
| 2023 Apr30 ET (FN) | 245 | 118 |
| 2023 Apr30 ET (FN) | 249 | 119 |
| 2023 Jan-Term Quiz-2 | 239 | 120 |
| 2023 Jan-Term Quiz-2 | 242 | 121, 122 |
| 2023 Jan-Term Quiz-2 | 243 | 123 |
| 2023 Jan-Term Quiz-2 | 244 | 124 |
| 2023 Jan-Term Quiz-2 | 245 | 125 |
| 2023 Feb26 Quiz-1 | 250 | 126 |
| 2023 Feb26 Quiz-1 | 251 | 127 |
| 2023 Feb26 Quiz-1 | 252 | 127 |
| 2023 Feb26 Quiz-1 | 253 | 128 |
| 2022 Dec11 ET (AN) | 167 | 129 |
| 2022 Dec11 ET (AN) | 168 | 129 |
| 2022 Dec11 ET (FN) | 166 | 130 |
| 2022 Dec11 ET (FN) | 168 | 130 |
| 2022 Dec11 ET (FN) | 174 | 131 |
| 2022 Oct16 Quiz-1 | 243 | 132 |
| 2022 Oct16 Quiz-1 | 247 | 132 |
| 2022 Aug07 ET (AN) | 446 | 133 |
| 2022 Aug07 ET (AN) | 447 | 133 |
| 2022 Aug07 ET (AN) | 461 | 134 |
| 2022 Aug07 ET (AN) | 463 | 135 |
| 2022 Aug07 ET (FN) | 346 | 136 |
| 2022 Aug07 ET (FN) | 356 | 136 |
| 2022 Aug07 ET (FN) | 360 | 137, 138 |
| 2022 Aug07 ET (FN) | 363 | 138, 139 |
| 2022 July10 Quiz-2 | 244 | 140 |
| 2022 July10 Quiz-2 | 245 | 140 |
| 2022 July10 Quiz-2 | 246 | 141, 142 |
| 2022 July10 Quiz-2 | 256 | 142 |
| 2022 Jun05 Quiz-1 | 263 | 143 |
| 2022 Jun05 Quiz-1 | 264 | 143 |
| 2022 Jun05 Quiz-1 | 266 | 143 |
| 2022 Jun05 Quiz-1 | 273 | 144 |
| 2022 Apr03 ET (AN) | 409 | 145 |
| 2022 Apr03 ET (AN) | 421 | 145 |
| 2022 Apr03 ET (FN) | 364 | 146 |
| 2022 Apr03 ET (FN) | 371 | 147 |
| 2022 Jan-Term Quiz-2 | 200 | 148 |
| 2022 Jan-Term Quiz-2 | 202 | 149 |
| 2022 Jan-Term Quiz-2 | 203 | 150 |
| 2022 Jan-Term Quiz-2 | 204 | 151 |
| 2022 Jan-Term Quiz-2 | 205 | 151 |
| 2022 Jan-Term Quiz-1 | 153 | 152 |
| 2022 Jan-Term Quiz-1 | 157 | 153 |
| 2022 Jan-Term Quiz-1 | 165 | 153 |
| 2022 Jan-Term Quiz-1 | 166 | 154 |

## Week 5 questions

| Exam | Question | PDF pages |
|---|---:|---|
| 2026 Nov15 Quiz-1 | 8 | 1 |
| 2026 Sept13 ET (AN) | 16 | 2 |
| 2026 Sept13 ET (AN) | 23 | 3 |
| 2026 Sept13 ET (AN) | 24 | 3 |
| 2026 Sept13 ET (FN) | 6 | 4 |
| 2026 Sept13 ET (FN) | 13 | 5 |
| 2026 Sept13 ET (FN) | 14 | 5 |
| 2026 Sept13 ET (FN) | 24 | 6 |
| 2026 July19 Quiz-1 | 10 | 7 |
| 2026 July19 Quiz-1 | 13 | 8 |
| 2026 May10 ET (AN) | 4 | 9 |
| 2026 May10 ET (AN) | 18 | 9 |
| 2026 May10 ET (AN) | 19 | 10 |
| 2026 May10 ET (FN) | 2 | 11 |
| 2026 May10 ET (FN) | 9 | 12 |
| 2026 May10 ET (FN) | 10 | 13 |
| 2026 May10 ET (FN) | 12 | 13 |
| 2026 May10 ET (FN) | 15 | 14 |
| 2026 Mar15 Quiz-1 | 10 | 15 |
| 2026 Mar15 Quiz-1 | 13 | 15 |
| 2025 Dec21 ET (AN) | 14 | 16 |
| 2025 Dec21 ET (AN) | 15 | 17, 18 |
| 2025 Dec21 ET (AN) | 16 | 18 |
| 2025 Dec21 ET (AN) | 17 | 18 |
| 2025 Dec21 ET (AN) | 21 | 19 |
| 2025 Dec21 ET (FN) | 9 | 20 |
| 2025 Dec21 ET (FN) | 13 | 20, 21 |
| 2025 Dec21 ET (FN) | 14 | 22 |
| 2025 Dec21 ET (FN) | 15 | 23 |
| 2025 Dec21 ET (FN) | 16 | 24 |
| 2025 Dec21 ET (FN) | 17 | 24 |
| 2025 Oct26 Quiz-1 | 139 | 25 |
| 2025 Aug31 ET (AN) | 383 | 26 |
| 2025 Aug31 ET (AN) | 389 | 27 |
| 2025 Aug31 ET (AN) | 392 | 27 |
| 2025 Aug31 ET (AN) | 394 | 27 |
| 2025 Aug31 ET (FN) | 346 | 28 |
| 2025 Aug31 ET (FN) | 352 | 29 |
| 2025 Aug31 ET (FN) | 353 | 30 |
| 2025 Aug31 ET (FN) | 354 | 30 |
| 2025 July13 Quiz-1 | 233 | 31 |
| 2025 Apr13 ET (FN) | 27 | 32 |
| 2025 Apr13 ET (FN) | 41 | 32 |
| 2025 Feb23 Quiz-1 | 245 | 33 |
| 2024 Dec22 ET (AN) | 432 | 34 |
| 2024 Dec22 ET (AN) | 442 | 35 |
| 2024 Dec22 ET (AN) | 443 | 36 |
| 2024 Dec22 ET (FN) | 311 | 37 |
| 2024 Dec22 ET (FN) | 313 | 38 |
| 2024 Dec22 ET (FN) | 314 | 39 |
| 2024 Dec22 ET (FN) | 318 | 40 |
| 2024 Dec22 ET (FN) | 319 | 41 |
| 2024 Oct27 Quiz-1 | 146 | 42, 43 |
| 2024 Sept01 ET (AN) | 397 | 44, 45 |
| 2024 Sept01 ET (AN) | 399 | 46 |
| 2024 Sept01 ET (AN) | 403 | 47 |
| 2024 Sept01 ET (AN) | 406 | 48, 49 |
| 2024 July07 Quiz-1 | 168 | 50, 51 |
| 2024 Apr28 ET (AN) | 395 | 52 |
| 2024 Apr28 ET (AN) | 397 | 52 |
| 2024 Apr28 ET (AN) | 401 | 53 |
| 2024 Apr28 ET (AN) | 404 | 53 |
| 2024 Apr28 ET (AN) | 406 | 54 |
| 2024 Apr28 ET (FN) | 293 | 55 |
| 2024 Apr28 ET (FN) | 294 | 55 |
| 2024 Apr28 ET (FN) | 296 | 56 |
| 2024 Apr28 ET (FN) | 299 | 56 |
| 2024 Apr28 ET (FN) | 302 | 57 |
| 2024 Apr28 ET (FN) | 304 | 57 |
| 2024 Mar24 Quiz-2 | 249 | 58 |
| 2024 Mar24 Quiz-2 | 251 | 59 |
| 2024 Mar24 Quiz-2 | 253 | 60 |
| 2024 Mar24 Quiz-2 | 257 | 61 |
| 2024 Feb25 Quiz-1 | 245 | 62 |
| 2024 Feb25 Quiz-1 | 248 | 63, 64 |
| 2024 Feb25 Quiz-1 | 255 | 64 |
| 2023 Dec24 ET (AN) | 218 | 65 |
| 2023 Dec24 ET (FN) | 275 | 66 |
| 2023 Dec24 ET (FN) | 280 | 67 |
| 2023 Dec03 Quiz-2 | 246 | 68 |
| 2023 Oct29 Quiz-1 | 227 | 69 |
| 2023 Oct29 Quiz-1 | 229 | 69 |
| 2023 Oct29 Quiz-1 | 232 | 70 |
| 2023 Oct29 Quiz-1 | 236 | 71 |
| 2023 Sept03 ET (AN) | 234 | 72 |
| 2023 Sept03 ET (AN) | 243 | 73 |
| 2023 Sept03 ET (AN) | 245 | 74 |
| 2023 Sept03 ET (AN) | 246 | 74 |
| 2023 Sept03 ET (FN) | 225 | 75 |
| 2023 Sept03 ET (FN) | 233 | 76 |
| 2023 Sept03 ET (FN) | 234 | 76 |
| 2023 Aug06 Quiz-2 | 237 | 77 |
| 2023 July16 Quiz-1 | 242 | 78, 79 |
| 2023 Apr30 ET (AN) | 241 | 80 |
| 2023 Apr30 ET (AN) | 244 | 81, 82, 83, 84, 85 |
| 2023 Apr30 ET (AN) | 245 | 85 |
| 2023 Apr30 ET (AN) | 246 | 86 |
| 2023 Apr30 ET (AN) | 252 | 87, 88, 89 |
| 2023 Apr30 ET (AN) | 253 | 90 |
| 2023 Apr30 ET (FN) | 240 | 91 |
| 2023 Apr30 ET (FN) | 248 | 92 |
| 2023 Apr30 ET (FN) | 250 | 93, 94, 95, 96, 97 |
| 2023 Apr30 ET (FN) | 251 | 97 |
| 2023 Apr30 ET (FN) | 252 | 98, 99, 100, 101 |
| 2023 Apr30 ET (FN) | 253 | 101 |
| 2023 Jan-Term Quiz-2 | 231 | 102 |
| 2023 Jan-Term Quiz-2 | 236 | 103 |
| 2023 Feb26 Quiz-1 | 249 | 104 |
| 2023 Feb26 Quiz-1 | 255 | 104 |
| 2023 Feb26 Quiz-1 | 256 | 105 |
| 2022 Dec11 ET (AN) | 172 | 106 |
| 2022 Dec11 ET (AN) | 176 | 107 |
| 2022 Dec11 ET (FN) | 171 | 108 |
| 2022 Dec11 ET (FN) | 172 | 109 |
| 2022 Dec11 ET (FN) | 173 | 110 |
| 2022 Dec11 ET (FN) | 175 | 111 |
| 2022 Dec11 ET (FN) | 176 | 112 |
| 2022 Sep-Term Quiz-2 | 266 | 113, 114 |
| 2022 Sep-Term Quiz-2 | 272 | 115 |
| 2022 Sep-Term Quiz-2 | 277 | 116, 117, 118 |
| 2022 Sep-Term Quiz-2 | 278 | 118 |
| 2022 Sep-Term Quiz-2 | 279 | 118 |
| 2022 Oct16 Quiz-1 | 238 | 119 |
| 2022 Oct16 Quiz-1 | 239 | 120 |
| 2022 Oct16 Quiz-1 | 245 | 121 |
| 2022 Oct16 Quiz-1 | 248 | 122 |
| 2022 Aug07 ET (AN) | 452 | 123, 124 |
| 2022 Aug07 ET (AN) | 454 | 124 |
| 2022 Aug07 ET (FN) | 352 | 125 |
| 2022 July10 Quiz-2 | 243 | 126 |
| 2022 July10 Quiz-2 | 247 | 126 |
| 2022 July10 Quiz-2 | 249 | 127, 128 |
| 2022 July10 Quiz-2 | 255 | 129 |
| 2022 July10 Quiz-2 | 259 | 130, 131, 132, 133 |
| 2022 July10 Quiz-2 | 260 | 133, 134, 135, 136 |
| 2022 Jun05 Quiz-1 | 262 | 137 |
| 2022 Apr03 ET (AN) | 406 | 138 |
| 2022 Apr03 ET (AN) | 413 | 139 |
| 2022 Apr03 ET (AN) | 429 | 140 |
| 2022 Apr03 ET (FN) | 356 | 141 |
| 2022 Apr03 ET (FN) | 363 | 142 |
| 2022 Apr03 ET (FN) | 377 | 143 |
| 2022 Apr03 ET (FN) | 379 | 143 |
| 2022 Jan-Term Quiz-2 | 193 | 144 |
| 2022 Jan-Term Quiz-2 | 194 | 145 |
| 2022 Jan-Term Quiz-2 | 206 | 146 |
| 2022 Jan-Term Quiz-2 | 209 | 147 |
| 2022 Jan-Term Quiz-2 | 210 | 148, 149, 150 |
| 2022 Jan-Term Quiz-2 | 211 | 151, 152, 153 |

## Week 6 questions

| Exam | Question | PDF pages |
|---|---:|---|
| 2026 Sept13 ET (AN) | 4 | 1 |
| 2026 Sept13 ET (AN) | 5 | 2 |
| 2026 Sept13 ET (AN) | 6 | 2 |
| 2026 Sept13 ET (AN) | 15 | 3 |
| 2026 Sept13 ET (AN) | 17 | 3, 4 |
| 2026 Sept13 ET (AN) | 18 | 5, 6 |
| 2026 Sept13 ET (AN) | 22 | 6 |
| 2026 Sept13 ET (FN) | 7 | 7 |
| 2026 Sept13 ET (FN) | 11 | 8 |
| 2026 Sept13 ET (FN) | 15 | 8 |
| 2026 Sept13 ET (FN) | 16 | 9, 10 |
| 2026 Sept13 ET (FN) | 17 | 10, 11 |
| 2026 Sept13 ET (FN) | 19 | 12 |
| 2026 Sept13 ET (FN) | 20 | 13 |
| 2026 May10 ET (AN) | 3 | 14 |
| 2026 May10 ET (AN) | 7 | 14 |
| 2026 May10 ET (AN) | 11 | 14 |
| 2026 May10 ET (AN) | 12 | 15 |
| 2026 May10 ET (AN) | 16 | 16 |
| 2026 May10 ET (AN) | 20 | 16, 17, 18 |
| 2026 May10 ET (AN) | 21 | 18 |
| 2026 May10 ET (FN) | 4 | 19 |
| 2026 May10 ET (FN) | 5 | 19 |
| 2026 May10 ET (FN) | 6 | 19 |
| 2026 May10 ET (FN) | 8 | 20 |
| 2026 May10 ET (FN) | 13 | 21 |
| 2026 May10 ET (FN) | 18 | 22 |
| 2026 May10 ET (FN) | 20 | 23, 24, 25 |
| 2026 May10 ET (FN) | 21 | 25 |
| 2025 Dec21 ET (AN) | 6 | 26 |
| 2025 Dec21 ET (AN) | 18 | 27 |
| 2025 Dec21 ET (AN) | 19 | 28 |
| 2025 Dec21 ET (FN) | 4 | 29 |
| 2025 Dec21 ET (FN) | 6 | 30 |
| 2025 Dec21 ET (FN) | 18 | 31 |
| 2025 Dec21 ET (FN) | 19 | 32 |
| 2025 Aug31 ET (AN) | 381 | 33 |
| 2025 Aug31 ET (AN) | 384 | 33 |
| 2025 Aug31 ET (AN) | 385 | 34 |
| 2025 Aug31 ET (AN) | 386 | 34 |
| 2025 Aug31 ET (AN) | 393 | 35 |
| 2025 Aug31 ET (FN) | 347 | 36 |
| 2025 Aug31 ET (FN) | 348 | 37 |
| 2025 Aug31 ET (FN) | 350 | 37 |
| 2025 Aug31 ET (FN) | 355 | 38 |
| 2025 Apr13 ET (FN) | 26 | 39, 40 |
| 2025 Apr13 ET (FN) | 28 | 41 |
| 2025 Apr13 ET (FN) | 30 | 41 |
| 2025 Apr13 ET (FN) | 36 | 42 |
| 2024 Dec22 ET (AN) | 435 | 43 |
| 2024 Dec22 ET (AN) | 437 | 43 |
| 2024 Dec22 ET (AN) | 441 | 43 |
| 2024 Dec22 ET (FN) | 307 | 44 |
| 2024 Dec22 ET (FN) | 308 | 45, 46 |
| 2024 Dec22 ET (FN) | 315 | 46 |
| 2024 Dec22 ET (FN) | 317 | 47 |
| 2024 Dec22 ET (FN) | 320 | 47 |
| 2024 Sept01 ET (AN) | 398 | 48 |
| 2024 Sept01 ET (AN) | 402 | 48 |
| 2024 Sept01 ET (AN) | 404 | 49 |
| 2024 Sept01 ET (AN) | 407 | 50 |
| 2024 Sept01 ET (AN) | 408 | 51, 52 |
| 2024 Apr28 ET (AN) | 399 | 53 |
| 2024 Apr28 ET (AN) | 400 | 53 |
| 2024 Apr28 ET (AN) | 403 | 54 |
| 2024 Apr28 ET (AN) | 407 | 55 |
| 2024 Apr28 ET (FN) | 298 | 56 |
| 2024 Apr28 ET (FN) | 300 | 56, 57 |
| 2024 Apr28 ET (FN) | 303 | 57 |
| 2024 Apr28 ET (FN) | 306 | 58, 59 |
| 2024 Mar24 Quiz-2 | 255 | 60 |
| 2024 Mar24 Quiz-2 | 258 | 61, 62 |
| 2024 Mar24 Quiz-2 | 259 | 63 |
| 2024 Mar24 Quiz-2 | 260 | 64, 65 |
| 2023 Dec24 ET (AN) | 222 | 66, 67 |
| 2023 Dec24 ET (AN) | 223 | 68 |
| 2023 Dec24 ET (AN) | 224 | 68 |
| 2023 Dec24 ET (AN) | 227 | 69, 70 |
| 2023 Dec24 ET (FN) | 278 | 71, 72 |
| 2023 Dec24 ET (FN) | 281 | 73, 74 |
| 2023 Dec24 ET (FN) | 283 | 75, 76 |
| 2023 Dec24 ET (FN) | 284 | 77 |
| 2023 Dec03 Quiz-2 | 245 | 78, 79 |
| 2023 Dec03 Quiz-2 | 247 | 79 |
| 2023 Dec03 Quiz-2 | 248 | 80 |
| 2023 Dec03 Quiz-2 | 249 | 80 |
| 2023 Dec03 Quiz-2 | 251 | 81, 82 |
| 2023 Dec03 Quiz-2 | 252 | 83, 84 |
| 2023 Dec03 Quiz-2 | 253 | 85, 86 |
| 2023 Sept03 ET (AN) | 233 | 87 |
| 2023 Sept03 ET (AN) | 237 | 87 |
| 2023 Sept03 ET (FN) | 222 | 88, 89 |
| 2023 Sept03 ET (FN) | 223 | 89 |
| 2023 Sept03 ET (FN) | 224 | 89 |
| 2023 Aug06 Quiz-2 | 236 | 90 |
| 2023 Aug06 Quiz-2 | 239 | 90 |
| 2023 Aug06 Quiz-2 | 240 | 91 |
| 2023 Aug06 Quiz-2 | 241 | 92 |
| 2023 Aug06 Quiz-2 | 242 | 93 |
| 2023 Aug06 Quiz-2 | 244 | 94 |
| 2023 Aug06 Quiz-2 | 245 | 94 |
| 2023 Apr30 ET (AN) | 242 | 95 |
| 2023 Apr30 ET (AN) | 243 | 96 |
| 2023 Apr30 ET (AN) | 249 | 97, 98 |
| 2023 Apr30 ET (AN) | 250 | 98 |
| 2023 Apr30 ET (AN) | 254 | 99 |
| 2023 Apr30 ET (FN) | 241 | 100 |
| 2023 Apr30 ET (FN) | 242 | 101 |
| 2023 Apr30 ET (FN) | 244 | 102, 103 |
| 2023 Apr30 ET (FN) | 246 | 103 |
| 2023 Apr30 ET (FN) | 247 | 104 |
| 2023 Jan-Term Quiz-2 | 232 | 105 |
| 2023 Jan-Term Quiz-2 | 233 | 105 |
| 2023 Jan-Term Quiz-2 | 234 | 106 |
| 2023 Jan-Term Quiz-2 | 235 | 107 |
| 2023 Jan-Term Quiz-2 | 237 | 107 |
| 2023 Jan-Term Quiz-2 | 240 | 108 |
| 2023 Jan-Term Quiz-2 | 241 | 108 |
| 2022 Dec11 ET (AN) | 169 | 109 |
| 2022 Dec11 ET (AN) | 170 | 109 |
| 2022 Dec11 ET (AN) | 177 | 110 |
| 2022 Dec11 ET (FN) | 169 | 111 |
| 2022 Dec11 ET (FN) | 170 | 111 |
| 2022 Dec11 ET (FN) | 177 | 112 |
| 2022 Sep-Term Quiz-2 | 265 | 113 |
| 2022 Sep-Term Quiz-2 | 267 | 114 |
| 2022 Sep-Term Quiz-2 | 268 | 114 |
| 2022 Sep-Term Quiz-2 | 269 | 114 |
| 2022 Sep-Term Quiz-2 | 270 | 115 |
| 2022 Sep-Term Quiz-2 | 271 | 116 |
| 2022 Sep-Term Quiz-2 | 274 | 117, 118 |
| 2022 Sep-Term Quiz-2 | 275 | 118 |
| 2022 Sep-Term Quiz-2 | 276 | 119 |
| 2022 Aug07 ET (AN) | 445 | 120 |
| 2022 Aug07 ET (AN) | 448 | 120 |
| 2022 Aug07 ET (AN) | 450 | 121 |
| 2022 Aug07 ET (AN) | 451 | 121, 122 |
| 2022 Aug07 ET (AN) | 460 | 122 |
| 2022 Aug07 ET (FN) | 344 | 123 |
| 2022 Aug07 ET (FN) | 350 | 123 |
| 2022 Aug07 ET (FN) | 351 | 124, 125 |
| 2022 Aug07 ET (FN) | 361 | 125 |
| 2022 Aug07 ET (FN) | 362 | 126 |
| 2022 July10 Quiz-2 | 248 | 127 |
| 2022 July10 Quiz-2 | 250 | 127 |
| 2022 July10 Quiz-2 | 251 | 128, 129 |
| 2022 July10 Quiz-2 | 252 | 130, 131 |
| 2022 July10 Quiz-2 | 257 | 132 |
| 2022 Apr03 ET (AN) | 411 | 133 |
| 2022 Apr03 ET (AN) | 412 | 133, 134, 135 |
| 2022 Apr03 ET (FN) | 357 | 136 |
| 2022 Apr03 ET (FN) | 361 | 137 |
| 2022 Apr03 ET (FN) | 362 | 137, 138 |
| 2022 Apr03 ET (FN) | 366 | 139 |
| 2022 Apr03 ET (FN) | 372 | 140 |
| 2022 Apr03 ET (FN) | 373 | 141, 142 |
| 2022 Apr03 ET (FN) | 375 | 142 |
| 2022 Apr03 ET (FN) | 378 | 143 |
| 2022 Jan-Term Quiz-2 | 195 | 144 |
| 2022 Jan-Term Quiz-2 | 196 | 144 |
| 2022 Jan-Term Quiz-2 | 197 | 145 |
| 2022 Jan-Term Quiz-2 | 198 | 146 |
| 2022 Jan-Term Quiz-2 | 201 | 147 |
| 2022 Jan-Term Quiz-2 | 207 | 147 |

## Week 7 questions

| Exam | Question | PDF pages |
|---|---:|---|
| 2026 Nov15 Quiz-1 | 5 | 1 |
| 2026 Nov15 Quiz-1 | 7 | 1 |
| 2026 July19 Quiz-1 | 12 | 2 |
| 2026 May10 ET (AN) | 14 | 3 |
| 2026 May10 ET (AN) | 17 | 3 |
| 2026 May10 ET (FN) | 7 | 4 |
| 2026 Mar15 Quiz-1 | 12 | 5 |
| 2025 Dec21 ET (AN) | 11 | 6 |
| 2025 Dec21 ET (FN) | 2 | 7 |
| 2025 Dec21 ET (FN) | 11 | 7 |
| 2025 Dec21 ET (FN) | 21 | 8 |
| 2025 Oct26 Quiz-1 | 133 | 9 |
| 2025 Oct26 Quiz-1 | 141 | 9 |
| 2025 Aug31 ET (AN) | 377 | 10, 11 |
| 2025 Aug31 ET (AN) | 382 | 11 |
| 2025 Aug31 ET (AN) | 391 | 11 |
| 2025 Aug31 ET (AN) | 395 | 12 |
| 2025 Aug31 ET (FN) | 341 | 13, 14 |
| 2025 Aug31 ET (FN) | 345 | 14 |
| 2025 Aug31 ET (FN) | 357 | 14 |
| 2025 July13 Quiz-1 | 229 | 15 |
| 2025 July13 Quiz-1 | 230 | 15 |
| 2025 Apr13 ET (FN) | 32 | 16 |
| 2025 Apr13 ET (FN) | 37 | 16 |
| 2023 Sept03 ET (AN) | 244 | 17 |
| 2023 Sept03 ET (FN) | 232 | 18 |
| 2023 July16 Quiz-1 | 247 | 19, 20, 21, 22, 23, 24 |
| 2023 Jan-Term Quiz-2 | 238 | 25, 26 |
| 2022 Aug07 ET (AN) | 453 | 27 |
| 2022 Aug07 ET (FN) | 348 | 28 |
| 2022 Apr03 ET (AN) | 426 | 29, 30 |
| 2022 Apr03 ET (FN) | 374 | 31 |
| 2022 Apr03 ET (FN) | 376 | 32 |

## Week 8 questions

| Exam | Question | PDF pages |
|---|---:|---|
| 2026 Sept13 ET (AN) | 7 | 1 |
| 2026 Sept13 ET (AN) | 11 | 1 |
| 2026 Sept13 ET (FN) | 8 | 2 |
| 2026 Sept13 ET (FN) | 10 | 2 |
| 2026 May10 ET (AN) | 8 | 3 |
| 2026 May10 ET (AN) | 15 | 3 |
| 2026 May10 ET (FN) | 14 | 4 |
| 2026 May10 ET (FN) | 19 | 4 |
| 2025 Dec21 ET (AN) | 20 | 5 |
| 2025 Apr13 ET (FN) | 38 | 6 |
| 2022 Aug07 ET (AN) | 444 | 7, 8 |
| 2022 Aug07 ET (AN) | 456 | 8 |
| 2022 Aug07 ET (FN) | 345 | 9, 10 |
| 2022 Apr03 ET (FN) | 358 | 11 |
| 2022 Apr03 ET (FN) | 365 | 12 |

## Source notes printed in the PDFs

| Week | Question | Note |
|---:|---|---|
| 1 | 2024 July07 Quiz-1 Q159 | (A) says the same thing as (C). |
| 1 | 2023 Sept03 ET (AN) Q239 | in (C) the text has no quotes, so the shell removes the backslashes. Only (D) gives the shown output. |
| 2 | 2025 Aug31 ET (FN) Q351 | (A) works as well: once a variable is exported, its later value is passed on too. |
| 2 | 2022 Aug07 ET (AN) Q462 | `script1.sh` was copied, not moved, after `chmod 777`, so (C) runs as well. |
| 3 | 2026 Sept13 ET (FN) Q9 | `\w` shows the home folder as `~` in place of its full path. |
| 3 | 2025 Dec21 ET (FN) Q20 | `\w` shows the home folder as `~`, so the real prompt is `[iitm@linuxbox ~/projects]$`. |
| 3 | 2025 Feb23 Quiz-1 Q249 | `&;` is a syntax error. The commands work without the semicolon. |
| 3 | 2024 Oct27 Quiz-1 Q140 | in (C) the first PID is stored inside a background subshell, so it prints empty. |
| 3 | 2024 July07 Quiz-1 Q166 | a link's target is read from the folder that holds the link, so (A) makes a broken link. `ln -s 2024 projects/current`, option (C), works. |
| 3 | 2024 Mar24 Quiz-2 Q254 | (B) removes only 70 to 79. (K) and (L) compare names such as `70.txt` as numbers, which gives an error. |
| 3 | 2024 Feb25 Quiz-1 Q243 | Ctrl+Z stops only a foreground job, but `sleep` was started with `&`. |
| 3 | 2024 Feb25 Quiz-1 Q250 | as printed, `test` has no value and counts as 0 in the sum, so c is 10 and d is 10, option (A). |
| 3 | 2023 Oct29 Quiz-1 Q223 | `\b` between a space and `/` is not a word edge, so GNU `grep` finds nothing with (A). |
| 3 | 2023 Feb26 Quiz-1 Q247 | as printed, `$(a + b)` tries to run a command named a. The sum needs `$(( ))`. |
| 3 | 2022 Oct16 Quiz-1 Q244 | without a `$`, `"-var-"` prints -var-, not -Wind-. |
| 3 | 2022 Aug07 ET (AN) Q457 | (B) has a link count of 1, so no other file is linked to it. |
| 3 | 2022 Aug07 ET (AN) Q459 | running this loop leaves 5 sleep processes. The morning paper has the opposite test (`\|\|`) with key 5, where 6 are left, so the two keys look swapped. |
| 3 | 2022 Aug07 ET (FN) Q359 | running this loop leaves 6 sleep processes. The afternoon paper has the opposite test (`&&`) with key 6, where 5 are left, so the two keys look swapped. |
| 3 | 2022 Apr03 ET (AN) Q418 | the highest %MEM in the list is 7.7, PID 8630, which is not among the options. |
| 4 | 2025 Dec21 ET (FN) Q8 | (C) prints the same three lines on this file. |
| 4 | 2025 Feb23 Quiz-1 Q247 | `find` also counts folders and everything inside subfolders. |
| 4 | 2025 Feb23 Quiz-1 Q250 | `\( \)` and `\{ \}` are the basic (BRE) form. In ERE they are written without the backslash. |
| 4 | 2024 Dec22 ET (AN) Q431 | `{1,}` means the same as `+`, so (B) is correct as well. |
| 4 | 2024 Oct27 Quiz-1 Q147 | `\( \)` and `\{ \}` are the basic (BRE) form. In ERE they are written without the backslash. (C) also matches the given address. |
| 4 | 2024 July07 Quiz-1 Q171 | `wc -w` in (D) counts all the words of the matching lines, not the number of matches. |
| 4 | 2024 July07 Quiz-1 Q172 | (C) and (D) are printed exactly alike. Their second part needs a dot at the end, so 192.168.x.x is not matched. (A) and (B) match addresses of both ranges. |
| 4 | 2024 Apr28 ET (AN) Q402 | (A) and (C) match the same lines with `grep -E`. |
| 4 | 2023 Dec24 ET (AN) Q220 | all four commands give the same output on this file. |
| 4 | 2023 Dec24 ET (FN) Q285 | the key fits the C locale. With en_US or en_IN sorting the first word is "a". |
| 4 | 2023 Oct29 Quiz-1 Q225 | (A) also matches all three formats. |
| 4 | 2023 Sept03 ET (AN) Q240 | the pattern in (B) also fits a GSTIN and allows only capital letters. |
| 4 | 2023 Feb26 Quiz-1 Q252 | a quoted `"$pat"` is compared as plain text, so none of the inputs prints MATCH. The key fits `$pat` without quotes. |
| 4 | 2023 Feb26 Quiz-1 Q253 | a plain `+` at the start is not read as a plus sign. It has to be `\+91` for the country code to match. |
| 4 | 2022 July10 Quiz-2 Q256 | all the printed commands give the same result with GNU `grep`. |
| 5 | 2025 Dec21 ET (FN) Q16 | bash prints "integer expression expected" but the script continues. |
| 5 | 2024 Dec22 ET (AN) Q432 | `30 2 * 6 1` means minute 30, hour 2, June, Monday: every Monday at 02:30 in June, option (A). |
| 5 | 2024 Dec22 ET (FN) Q313 | as printed, `fi (( ... ))` on one line is a syntax error. A new line is needed after `fi`. |
| 5 | 2024 Mar24 Quiz-2 Q251 | (B) copies the files and keeps the old ones. (C) and (D) give names such as `1.txt.md`. |
| 5 | 2024 Mar24 Quiz-2 Q253 | in (B), `$i` already ends in .txt, so `$i.txt` does not exist. |
| 5 | 2023 Dec24 ET (FN) Q280 | the loops set `line1_file1` and `line1_file2`, but the test reads `line_file1` and `line_file2`. These names have to match as well. |
| 5 | 2023 Oct29 Quiz-1 Q229 | `$pat = '...'` is not an assignment. It has to be `pat='...'`. |
| 5 | 2023 Sept03 ET (AN) Q243 | `i = 1` with spaces is an error, so `i` starts empty. The key reads it as `i=1`. |
| 5 | 2023 Apr30 ET (FN) Q250 | `cd` is built into the shell, so `xargs cd` cannot change the folder. `cd "$(ls -t -d */ \| head -1)"` works. |
| 5 | 2022 Dec11 ET (FN) Q175 | in the script of (D), `grep` and `sed` are given no file name, so as printed it does not work on `data`. |
| 5 | 2022 Oct16 Quiz-1 Q239 | bash has no `print` command, so as printed it gives "command not found". The key reads it as `echo`. |
| 5 | 2022 Jan-Term Quiz-2 Q211 | (A) uses `$file_tmp` before it is set. |
| 6 | 2026 May10 ET (AN) Q12 | running the script with GNU `sed` on the printed file gives 7 lines, option (A). |
| 6 | 2025 Dec21 ET (AN) Q18 | `s/apple/orange/2` changes only the second apple of each line, so the real output is option (C). |
| 6 | 2025 Dec21 ET (FN) Q4 | in (C), `OFS` is set after `$2` is changed, so the first line can be printed with spaces. |
| 6 | 2025 Aug31 ET (AN) Q381 | `gawk` patterns do not support back-references, so none of the printed commands really works. |
| 6 | 2025 Aug31 ET (AN) Q386 | `sed 11q` prints 11 lines, not 10. |
| 6 | 2024 Sept01 ET (AN) Q398 | with `END` only the last line is printed. The command works for every line only without the word `END`. |
| 6 | 2023 Dec24 ET (FN) Q283 | (A) prints token numbers, not customer ids, and (D) prints nothing on this data. |
| 6 | 2023 Sept03 ET (AN) Q237 | `sed -i` needs a file and cannot read from a pipe. Only the `g` flag in (C) is the needed change. |
| 6 | 2022 Sep-Term Quiz-2 Q271 | (C) sets no field separator, so it does not split at the colon. (D), with `FS=":"`, does. |
| 6 | 2022 Aug07 ET (AN) Q445 | the command in (D) is incomplete as printed. `grep -c '^$' input.txt` counts the empty lines. |
| 6 | 2022 Aug07 ET (FN) Q362 | (D) leaves a space after the colon: "name: Divya". |
| 7 | 2022 Aug07 ET (FN) Q348 | (D) `hostname -I` shows the IP address as well. |
| 8 | 2026 Sept13 ET (AN) Q7 | `git stage` is another name for `git add`, so (D) works as well. |

## Repeats left out

A repeat has the same question, the same data and the same right answer. The newest copy is kept; when both papers of one day have it, the morning copy is kept.

| Week | Left out | Kept copy |
|---:|---|---|
| 1 | 2022 Jan-Term Quiz-1 Q168 | 2022 Apr03 ET (FN) Q355 |
| 2 | 2024 Apr28 ET (AN) Q396 | 2024 Apr28 ET (FN) Q295 |
| 3 | 2024 Dec22 ET (AN) Q438 | 2024 Dec22 ET (FN) Q310 |
| 3 | 2024 July07 Quiz-1 Q164 | 2024 Oct27 Quiz-1 Q143 |
| 3 | 2024 July07 Quiz-1 Q165 | 2024 Oct27 Quiz-1 Q144 |
| 3 | 2023 Dec24 ET (AN) Q225 | 2024 Sept01 ET (AN) Q401 |
| 3 | 2022 Dec11 ET (AN) Q165 | 2023 Feb26 Quiz-1 Q246 |
| 3 | 2022 Dec11 ET (FN) Q165 | 2023 Feb26 Quiz-1 Q246 |
| 3 | 2022 Jun05 Quiz-1 Q267 | 2023 Oct29 Quiz-1 Q226 |
| 4 | 2024 July07 Quiz-1 Q162 | 2024 Oct27 Quiz-1 Q136 |
| 4 | 2023 Dec24 ET (AN) Q215 | 2023 Dec24 ET (FN) Q282 |
| 4 | 2023 Sept03 ET (AN) Q232 | 2023 Sept03 ET (FN) Q221 |
| 4 | 2023 Sept03 ET (FN) Q228 | 2023 Dec24 ET (FN) Q282 |
| 4 | 2023 Aug06 Quiz-2 Q243 | 2024 Dec22 ET (AN) Q436 |
| 4 | 2022 Dec11 ET (AN) Q166 | 2022 Dec11 ET (FN) Q166 |
| 4 | 2022 Dec11 ET (AN) Q174 | 2022 Dec11 ET (FN) Q174 |
| 4 | 2022 Oct16 Quiz-1 Q242 | 2023 Aug06 Quiz-2 Q238 |
| 4 | 2022 Apr03 ET (AN) Q414 | 2022 Apr03 ET (FN) Q364 |
| 4 | 2022 Apr03 ET (FN) Q359 | 2022 Jun05 Quiz-1 Q263 |
| 5 | 2024 Dec22 ET (AN) Q434 | 2024 Dec22 ET (FN) Q314 |
| 5 | 2024 Dec22 ET (AN) Q439 | 2024 Dec22 ET (FN) Q313 |
| 5 | 2024 Apr28 ET (AN) Q394 | 2024 Apr28 ET (FN) Q293 |
| 5 | 2023 Dec24 ET (AN) Q226 | 2023 Dec24 ET (FN) Q275 |
| 5 | 2023 Sept03 ET (FN) Q229 | 2024 Apr28 ET (AN) Q404 |
| 5 | 2022 Dec11 ET (AN) Q171 | 2022 Dec11 ET (FN) Q171 |
| 5 | 2022 Dec11 ET (AN) Q173 | 2022 Dec11 ET (FN) Q173 |
| 5 | 2022 Dec11 ET (AN) Q175 | 2022 Dec11 ET (FN) Q175 |
| 5 | 2022 Dec11 ET (FN) Q167 | 2024 Mar24 Quiz-2 Q257 |
| 5 | 2022 Oct16 Quiz-1 Q249 | 2023 Oct29 Quiz-1 Q229 |
| 5 | 2022 Apr03 ET (AN) Q427 | 2022 Apr03 ET (FN) Q377 |
| 6 | 2024 Dec22 ET (AN) Q430 | 2024 Dec22 ET (FN) Q308 |
| 6 | 2023 Dec24 ET (FN) Q273 | 2024 Sept01 ET (AN) Q402 |
| 6 | 2023 Sept03 ET (AN) Q235 | 2024 Mar24 Quiz-2 Q258 |
| 6 | 2023 Sept03 ET (FN) Q230 | 2024 Apr28 ET (FN) Q306 |
| 6 | 2022 Dec11 ET (AN) Q178 | 2024 Apr28 ET (AN) Q407 |
| 6 | 2022 Dec11 ET (FN) Q178 | 2024 Apr28 ET (AN) Q407 |
| 6 | 2022 July10 Quiz-2 Q258 | 2024 Mar24 Quiz-2 Q260 |
| 6 | 2022 Apr03 ET (AN) Q407 | 2022 Apr03 ET (FN) Q357 |
| 6 | 2022 Apr03 ET (AN) Q416 | 2022 Apr03 ET (FN) Q366 |
| 6 | 2022 Apr03 ET (AN) Q422 | 2022 Apr03 ET (FN) Q372 |
| 6 | 2022 Apr03 ET (AN) Q423 | 2022 Apr03 ET (FN) Q373 |
| 6 | 2022 Apr03 ET (AN) Q425 | 2022 Apr03 ET (FN) Q375 |
| 6 | 2022 Apr03 ET (AN) Q428 | 2022 Apr03 ET (FN) Q378 |
| 6 | 2022 Jan-Term Quiz-2 Q208 | 2022 Apr03 ET (FN) Q357 |
| 7 | 2022 Apr03 ET (AN) Q424 | 2022 Apr03 ET (FN) Q374 |
| 7 | 2022 Jan-Term Quiz-2 Q199 | 2023 Jan-Term Quiz-2 Q238 |
| 8 | 2022 Apr03 ET (AN) Q408 | 2022 Apr03 ET (FN) Q358 |
| 8 | 2022 Apr03 ET (AN) Q415 | 2022 Apr03 ET (FN) Q365 |
