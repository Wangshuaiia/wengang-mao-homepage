# FMMS050 Migration Report

The course portal is at [courses/fmms050/index.html](courses/fmms050/index.html). The course title and **Course materials** link on the Courses page both open the portal. The original course repository remains unchanged.

## Source and migrated files

The migration uses [wengangmao/fmms050 at commit 2a0fdb5](https://github.com/wengangmao/fmms050/tree/2a0fdb5b770a4dcc686a6aa0f84ed5e7993e6890). It follows the original table of contents, with Projects and Assignments between Parts 4 and 5. The wavelets note is available as supplementary reading in Part 5, where it belongs by source directory.

| Material | Files copied |
| --- | ---: |
| Markdown notes and project instructions | 33 |
| PDF slides and project brief | 18 |
| Jupyter notebooks | 17 |
| CSV datasets | 7 |
| Project data ZIP archives | 2 |
| Source images | 121 |
| **Total original course files** | **198** |

The original materials retain their paths under `courses/fmms050/contents/`. The upstream README, table of contents and Jupyter Book configuration are also preserved. There are 33 rendered notes or project pages and 17 rendered notebook previews. Only assets used by the rendered pages were taken from the new Jupyter Book build. Repository metadata, checkpoints, OS metadata and build caches were excluded.

## External downloads

- [Complete upstream ZIP](https://github.com/wengangmao/fmms050/archive/refs/heads/main.zip) includes the upstream repository tree.
- [Lecture 4 MATLAB dataset](https://raw.githubusercontent.com/wengangmao/fmms050/main/contents/P2_regression/tutorials/lecture4/data_orsay_2017.mat) is approximately 84.5 MB. Save it as `contents/P2_regression/tutorials/lecture4/data_orsay_2017.mat`, alongside `examples.ipynb`, and run the notebook from that folder. The original download was verified byte-for-byte against the cloned file.
- The [original course site](https://wengangmao.github.io/fmms050/contents/introduction.html) remains available as a reference.

## Availability and rendering

- Parts 5 and 6 keep the source's **Upcoming** labels. Only files present in the source are displayed. Several notes in these parts are outlines, with no matching slide decks or notebooks in the source.
- MyST notes were rendered with Jupyter Book. Notebook previews display saved outputs. Notebook code was not executed, so runtime requirements and results were not retested. MathJax loads from jsDelivr to display equations.
- Legacy file paths in rendered notes were corrected where the destination could be identified. The original downloads retain their text and links. The upstream Kalman example-code note lacks a Markdown heading, which produces a Jupyter Book table-of-contents warning. The portal gives it an explicit title and link.
- The site uses relative paths and was tested at the GitHub Pages project subpath and at a domain root. Verification covered 3,275 local link and asset references on 52 HTML pages, all 198 original files, desktop and mobile layouts, the course search, sample equations and images, and both Courses entry points.

## Authorship and publishing permission

The upstream configuration credits Wengang Mao and lists copyright years 2023–2024. The migration preserves those source notices and credits Wengang Mao and the original contributors on the portal. The source repository contains no blanket course redistribution license, and on 14 December 2026 the requester confirmed having permission from the rights holders to republish the notes, slides, notebooks, datasets and images on GitHub Pages. No new license is granted. Third-party materials and student-provided datasets remain subject to the applicable rights and any separate permission needed for further use.
