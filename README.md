# IITM System Commands Week Wise Questions

An unofficial, student-created System Commands question portal for the IIT Madras BS in Data Science and Applications. It has question PDFs with answer keys for Weeks 1–8, an interactive PDF reader and a topic guide for each week.

Live site: https://shiva-yadav-ds.github.io/System-Commands-WeekWise-Pyqs/

## Content

- 584 questions from 35 official System Commands papers (quizzes and end-term exams, 2022 to 2026), each placed in its syllabus week.
- Newest exam first inside every week; original question numbers are kept.
- A question repeated across papers is kept once. See `SC_weekwise_question_mapping.md` for the week rules, source papers and every repeat left out.

## Files

- `output/pdf/SC_week_N_QP.pdf`: the week PDFs, `N` = 1 to 8.
- `source/tex/SC_week_N_QP.tex` and `source/template.tex`: LaTeX sources (built with XeLaTeX; the question images are kept outside this repository).
- `seo-config.json`: live URL, PDF cache version and week descriptions.
- `scripts/build-seo.py`: regenerates the homepage metadata, the week pages, `sitemap.xml` and `robots.txt`.

After changing a PDF, update `pdf_version` in `seo-config.json` and `PDF_VERSION` in `app.js`, then run:

```sh
python3 scripts/build-seo.py
```

The generator needs only Python's standard library. Commit the generated HTML and sitemap; GitHub Pages needs no build step.

## Publish and indexing

1. The site deploys through GitHub Pages (`.github/workflows/static.yml`).
2. In Google Search Console, add a URL-prefix property for `https://shiva-yadav-ds.github.io/System-Commands-WeekWise-Pyqs/` and submit `https://shiva-yadav-ds.github.io/System-Commands-WeekWise-Pyqs/sitemap.xml`.

## Local preview

```sh
python3 -m http.server 8000
```

Curated by Shiva (25f1000035). Not affiliated with IIT Madras.
