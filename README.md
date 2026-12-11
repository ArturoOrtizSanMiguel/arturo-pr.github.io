# Personal website

Hosted free on GitHub Pages. You edit it in Pages CMS, a free point-and-click editor with forms and photo uploads, much like Wix.

## Editing

1. Go to [app.pagescms.org](https://app.pagescms.org) and sign in with GitHub.
2. Install the Pages CMS GitHub App when asked, and give it access to this repository.
3. Open the repository, pick a section in the sidebar, edit the form, and click **Save**. The live site updates within a couple of minutes.

| In Pages CMS | Controls |
|---|---|
| Home page and contact | Name, tagline, About me, header photo, photo row, email, links, CV PDF |
| Papers | Publications page and CV (papers with a *Status* go under "In progress") |
| Talks | CV page |
| Teaching and mentoring | Teaching and CV pages (grouped by role, each with its courses or projects) |
| Awards and grants | CV page |
| CV | Education, research experience, skills |

Anything left empty is hidden on the site. Descriptions accept LaTeX: `$K_{d,d}$`, `\emph{...}`, `\textbf{...}`.

## Rarely needed
- **Menu or page order:** `_config.yml`.
- **Teaching page intro text:** `teaching.md`.
- **Colors and fonts:** top of `assets/style.css`.
- **Publishing settings:** repository Settings → Pages (Deploy from a branch, `main`, `/ (root)`).
- **Custom domain** (e.g. `arturoortiz.com`, roughly $12/year): Settings → Pages → Custom domain.
