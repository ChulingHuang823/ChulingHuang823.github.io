# How to update this website on GitHub

This guide is for Chuling Huang. You can update the site from a web browser. GitHub rebuilds the public pages after each saved change.

Public site: [https://chulinghuang823.github.io/](https://chulinghuang823.github.io/)

Repository: [https://github.com/ChulingHuang823/ChulingHuang823.github.io](https://github.com/ChulingHuang823/ChulingHuang823.github.io)

Anyone can open the public site. Visitors do not need a GitHub account.

## Publish the site so anyone can view it

GitHub Pages has to be on, and the finished site files have to be on `master`. After that, the homepage is public at `https://chulinghuang823.github.io/`, the same kind of address as [https://michaeljsj.github.io/](https://michaeljsj.github.io/).

1. Sign in to GitHub as **ChulingHuang823**.
2. Open the repository. If it is still named `cv-huang`, go to **Settings → General**, rename it to `ChulingHuang823.github.io`, and save. That name is what gives the site the short public address.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, set **Source** to **GitHub Actions**.
5. Open the **Actions** tab, open **Deploy Academic Pages template site to Pages**, and click **Run workflow** on `master` if a run is not already in progress.
6. Wait until that run shows a green check.
7. Open [https://chulinghuang823.github.io/](https://chulinghuang823.github.io/) in a private browser window. The homepage should load without signing in.

If the Actions run fails with a Pages “Not Found” error, Pages is still off. Repeat steps 3 and 4, then run the workflow again.

## Before you start an update

1. Sign in to GitHub as **ChulingHuang823**.
2. Open the repository above.
3. Confirm you are on the **master** branch. The live site is built from `master`.

After you save a change, GitHub Actions rebuilds the site. Open the **Actions** tab and wait until the latest run of **Deploy Academic Pages template site to Pages** shows a green check. That usually takes a few minutes. Then reload [https://chulinghuang823.github.io/](https://chulinghuang823.github.io/). If you still see the old page, refresh with Command-Shift-R (Mac) or Control-Shift-R (Windows).

## How to edit an existing page

1. In the repository, open the file you want to change. The file list is in the next section.
2. Click the pencil icon (**Edit this file**).
3. Change the text. Leave the lines between the opening and closing `---` at the top of a Markdown file unless the instructions below say to edit them.
4. Scroll to **Commit changes**.
5. Write a short note, such as `Update contact email`.
6. Choose **Commit directly to the `master` branch**, then click **Commit changes**.

Keep quotation marks, colons, and indentation as they are. Those marks are part of the file format. If a page fails to build after an edit, open **Actions**, read the error, and restore the previous version of that file from its **History**.

## Which file to edit

| What you want to change | File |
| --- | --- |
| Homepage biography | `_pages/about.md` |
| Research page | `_pages/research.md` |
| Teaching overview | `_pages/teaching.md` |
| Presentations page | `_pages/presentations.md` |
| CV page text and download link | `_pages/cv.md` |
| Contact page | `_pages/contact.md` |
| Publications page note | `_pages/publications.html` |
| Sidebar name, title, email, photo, ORCID, Scholar | `_config.yml` |
| Top menu links | `_data/navigation.yml` |
| CV PDF | `files/` |
| Portrait photo | `images/chuling-huang-portrait.jpg` |
| One publication | a file in `_publications/` |
| One talk | a file in `_talks/` |
| One course | a file in `_teaching/` |

The publications list, talks list, and CV publication/talk/teaching lists are generated from those folders. Add or edit the individual files, and those lists update automatically.

## Update the sidebar and contact details

Open `_config.yml` and edit the `author:` block near the top:

```yaml
author:
  avatar           : "chuling-huang-portrait.jpg"
  name             : "Chuling Huang"
  bio              : "PhD candidate, Cornell ILR"
  location         : "Ithaca, NY"
  employer         : "Cornell ILR"
  email            : "ch935@cornell.edu"
  orcid            : "https://orcid.org/0000-0002-2828-0695"
  googlescholar    :
```

To show a Google Scholar, GitHub, or LinkedIn icon, put the full URL or username on that line. A blank line hides the icon.

If the email or ORCID changes, also update `_pages/contact.md`, `_pages/cv.md`, and `_data/authors.yml`.

## Replace the CV PDF

1. Export the new CV as a PDF. A dated filename is easiest, for example `cv-huang-2026-12.pdf`.
2. In the repository, open the `files` folder.
3. Click **Add file → Upload files**, drop the PDF, and commit to `master`.
4. Edit `_pages/cv.md`:
   - Change the date line, currently `April 2025`.
   - Change the download link so the filename matches the new PDF.
   - Update the education, honors, and other CV text on that page.
5. The CV menu opens `_pages/cv.md`. Keep that page’s download link pointed at the new PDF filename. The menu entry itself stays:

```yaml
  - title: "CV"
    url: /cv/
```

6. If you no longer need the old PDF, open it in `files/`, click the trash icon, and commit the deletion.

The CV page also pulls publications, talks, and teaching from their folders, so update those files as well when the CV changes.

## Add a publication

1. Open the `_publications` folder.
2. Click **Add file → Create new file**.
3. Name the file with the date first, then a short title, for example `2026-06-01-new-paper.md`.
4. Paste this template and fill it in:

```markdown
---
title: "Full paper title"
collection: publications
category: manuscripts
permalink: /publication/new-paper
date: 2026-06-01
venue: "Journal Name"
status: forthcoming
paperurl: "https://doi.org/..."
citation: "Huang, C. Forthcoming. &quot;Full paper title.&quot; <i>Journal Name</i>."
excerpt: "One or two sentences from the abstract."
---

A short note for the paper page.
```

Use one of these `category` values:

- `manuscripts` for peer-reviewed publications
- `working` for working papers
- `popular` for popular writing
- `translation` for translations

Keep `status: forthcoming` while the paper is forthcoming. Delete that line after it is published, and update the citation, venue, date, and DOI.

Also add the paper to `_pages/research.md` if it should appear in the research narrative.

To revise an existing paper, open its file in `_publications/` and edit it. To remove a paper, open the file, click the trash icon, and commit.

## Add a talk

1. Open `_talks`.
2. Create a file such as `2026-07-01-conference-name.md`.
3. Paste this template:

```markdown
---
title: "Talk title"
collection: talks
type: "Presentation"
permalink: /talks/2026-07-conference-name
venue: "Conference or workshop name"
date: 2026-07-01
location: "City, State or Country"
---

Presented at the conference or workshop, City, Month Year.
```

The Presentations page visitors see from the menu is `_pages/presentations.md`. After adding a talk file, also add the talk to that page.

## Add a course

1. Open `_teaching`.
2. Create a file such as `2026-fall-course-name.md`.
3. Paste this template:

```markdown
---
title: "Course title"
collection: teaching
type: "Teaching assistant"
permalink: /teaching/2026-fall-course-name
venue: "Cornell University, instructor names"
date: 2026-09-01
location: "Ithaca, NY"
---

Teaching assistant, Fall 2026.
```

Use `Guest lecturer` or `Teaching assistant` in `type`, matching the role.

Also add the course to `_pages/teaching.md`, which is the Teaching page visitors see from the menu.

## Replace the portrait

1. Prepare a square or portrait photo named `chuling-huang-portrait.jpg`.
2. Open the `images` folder.
3. Click **Add file → Upload files**, upload the new photo with that same filename, and commit.
4. GitHub will replace the old photo. The sidebar uses the filename set in `_config.yml` under `author.avatar`.

## Change the homepage or research description

- Homepage: edit the paragraphs in `_pages/about.md`.
- Research: edit `_pages/research.md`. Headings begin with `##` or `###`. Links look like `[Journal Name](https://doi.org/...)`.

## What to leave alone

These files control layout, styling, and GitHub’s build process. Everyday content updates do not require them:

- `_layouts/`
- `_includes/`
- `_sass/`
- `assets/`
- `.github/workflows/`
- `_config.yml` outside the site title, description, and `author:` block

## Optional: preview on your computer

If you want to see a change before it goes live:

```bash
bundle install
bundle exec jekyll serve -l -H localhost
```

Then open [http://localhost:4000](http://localhost:4000). This preview is optional. Saving on GitHub is enough to update the public site.
