# saldhahab.com

One website served with GitHub Pages: services, an About me page with the
project portfolio, and contact, all in one light theme on the SAldhahab palette.

| URL | File | What it is |
|---|---|---|
| `saldhahab.com` | `index.html` | Home: hero, services, process, contact banner |
| `saldhahab.com/about/` | `about/` | About me: bio and project portfolio |
| `saldhahab.com/projects/project-N.html` | `projects/` | Project case studies |
| `saldhahab.com/contact/` | `contact/` | Client request form |

## Structure

```
.
├── index.html          # home page: services and process
├── 404.html            # not-found page; forwards old /portfolio/ and /services/ links
├── assets/
│   ├── site.css        # shared styles for every page
│   ├── site.js         # shared behaviour: nav highlight, progress bar, reveal, back-to-top
│   ├── project.css     # extra styles for project case-study pages
│   ├── profile.jpg
│   ├── images/         # project photos, screenshots and cover art
│   └── brand/          # web-ready logo + favicon
├── about/              # About me: bio + portfolio cards
├── projects/           # project-1.html … project-6.html (case studies)
├── contact/            # index.html + contact.js (FormSubmit)
├── _brand/             # source logo / palette files (not published)
├── _documents/         # services catalog LaTeX + PDF (not published)
└── CNAME
```

Project pages keep prose, cards and tables light; technical figures (schematics,
code, timing diagrams) sit on Deep Tech Navy panels.

Folders starting with `_` are not published by GitHub Pages (Jekyll).

## Local preview

Folder links such as `contact/` need a web server:

```sh
python3 -m http.server 8000
# open http://localhost:8000
```

## Services catalog PDF

The services catalog is kept private in `_documents/` (not on the website)
and is built from LaTeX:

```sh
cd _documents
tectonic saldhahab-services-catalog.tex        # https://tectonic-typesetting.github.io
# or, with TeX Live installed:
latexmk -pdf saldhahab-services-catalog.tex && latexmk -c
```

Tectonic is a single download with no install; TeX Live on Ubuntu is
`sudo apt install texlive-latex-extra texlive-fonts-recommended latexmk`.
The web page uses shorter, plain-language wording; when a service is added or
removed, update both the services section of `index.html` and the catalog.

## Contact form

`contact/` posts to [FormSubmit](https://formsubmit.co), which emails each
request to contact@saldhahab.com (no account or server needed).
The very first submission sends an activation email to that address; click
**Activate Form** in it once, and every later request arrives directly.
