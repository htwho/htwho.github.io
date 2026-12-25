# H.-T. Lai Website

This repository contains the source code for my academic personal website:

[https://htwho.github.io/](https://htwho.github.io/)

The site presents my academic profile, curriculum vitae, research projects, publications, presentations, and contact information. Its current research themes include geophysics, fault-zone thermal monitoring, and planetary science.

## Website Sections

- `Home`: research overview and featured project
- `CV`: profile, education, work experience, and honors
- `Publications`: selected journal papers and conference proceedings
- `Presentations`: conference talks, posters, and workshop contributions
- `Projects`: research and technical project portfolio
- `Contact`: academic links and contact information


## Updating the Site

- **New presentation:** add an entry at the top of `_data/presentations.yml`. The Presentations page and the home page's "News" both update from it.
- **New publication:** add a Markdown file to `_publications/` with `title`, `authors`, `description`, `year`, `venue`, `doi` and `pdf` in its front matter. The Publications page groups entries by year automatically.
- **New project:** add a Markdown file to `_projects/`. `stage` and `stage_title` choose its group on the Projects page and `order` its position.
- **Navigation and profile links:** edit `_data/navigation.yml` and `_data/social.yml`.
- **Logo and icons:** the asteroid mark is `assets/images/brand/mark.svg`; `favicon.svg`, `apple-touch-icon.png` and `logo-512.png` sit beside it, and `favicon.ico` stays at the site root.
- **Images:** save figures as WebP (for example `cwebp -q 90 in.png -o out.webp`) under `assets/images/`, at most about 2000 px wide.

Preview locally with `bundle exec jekyll serve`.
