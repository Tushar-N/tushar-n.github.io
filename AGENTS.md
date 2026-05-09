# AGENTS.md

Personal academic homepage for Tushar Nagarajan, served by **GitHub Pages** (Jekyll, no custom build) at `https://tushar-n.github.io/`.

## What this site is

A single-page CV/publication list. There is no blog, no posts, no `_posts/` directory. The home page is composed by including two markdown fragments:

```
index.md → layout: default
  └── pages/about.md      ← bio, headshot, social icons, contact
  └── pages/research.md   ← publication table (auto-generated, do NOT hand-edit)
```

`pages/news.md` exists but is **not currently included anywhere** — older versions of the site rendered it; recent commits removed it (`91b83bc remove news - no longer updating`). Treat it as a historical artifact unless asked to revive it.

## Repo layout

```
_config.yml           Jekyll site config (title, GA id, kramdown). Minimal.
index.md              Home page; pulls in pages/about.md + pages/research.md.
feed.xml              Stock Jekyll RSS — built-in, no posts so it's effectively empty.
sitemap.xml           Stock Jekyll sitemap.

_layouts/             Page templates (Liquid + HTML).
  default.html          Wraps everything: head + header + content + footer.
  page.html             default + post-title block. Used for standalone pages with `layout: page`.
  post.html             Blog-post layout. Unused (no posts).
  class.html            Course-page layout that pulls a sibling `-course-materials.md`. Unused.

_includes/            Partials.
  head.html             <head>: stylesheet, fonts (Open Sans + Titillium Web), FontAwesome, AcademIcons.
  header.html           Site header + hamburger SVG + nav.
  nav.html              Renders site.data.menu (currently empty).
  footer.html           Footer with social links (gated on site.github_username/twitter_username — both unset, so most of the footer is hidden).
  analytics.html        GA4 (G-839NFDTDXG) — loaded site-wide via default.html.
  misc.html             Inline <style>+<script> for the "(+N authors)" expand/collapse buttons used in the publication table. Required by research.md — don't delete.

_data/
  menu.yml              Empty (0 lines). Nav loop iterates over nothing.

_sass/                Partials imported by css/main.scss.
  _base.scss            Typography, links, lists, code.
  _layout.scss          Footer columns, post header, h1 styling (purple Titillium Web).
  _header.scss          Desktop site header.
  _mobile-header.scss   Mobile header / hamburger menu behavior.
  _fancy-image.scss     Image hover styles.
  _syntax-highlighting.scss   Rouge syntax highlighting (unused — no code blocks on the live page).

css/
  main.scss             Imports the _sass partials and defines a couple of page-specific rules:
                        .events scrollbox, .researchtable layout (30/70 image/text split).
                        Has Jekyll front-matter (the empty `---` block) so Jekyll compiles it.

pages/
  about.md              Bio, headshot (images/face.jpg), social icons, contact line, CV link.
  research.md           **Generated** publication table. Each <tr> = one paper, with a thumbnail
                        cell and a markdown cell containing title/authors/venue/links.
                        Long author lists use the misc.html toggleMore/toggleLess buttons.
  news.md               Legacy news list. Not currently rendered.
  publications.json     Source of truth for publications. Editing this + re-running the
                        generator is the right way to update the publication list.
  cv.tex                Generated LaTeX CV (gitignored, optional output of the generator).

scripts/
  create_publications.py    Reads pages/publications.json and rewrites pages/research.md
                            (and optionally pages/cv.tex — currently commented out at the
                            bottom of the script). Stdlib only.

images/
  face.jpg              Headshot used in about.md. Only locally-served image on the site.

assets/                **gitignored.** Local mirror of the S3 bucket — interact via aws-cli
                       (see "Working with the bucket"). Subdirs: thumbnails/ for paper
                       teaser images served by the live site, papers/ for raw PDFs used
                       to extract those thumbnails.
                       The live site does NOT serve from here — image src URLs in research.md
                       point at https://tushar-n.s3.amazonaws.com/thumbnails/<name>.png.
```

## Common edits and how to do them

### Add or update a publication
1. Edit `pages/publications.json` — add a new object at the top (entries are rendered top-to-bottom). Schema:
   ```json
   {
     "title": "...",
     "thumbnail": "https://tushar-n.s3.amazonaws.com/thumbnails/<stub>_<Conf><YY>.png",
     "authors": ["First Author", "Tushar Nagarajan", "..."],
     "extra_authors": ["..."],          // optional; produces the "(+N authors)" toggle
     "venue": {"name": "CVPR", "year": 2025, "remark": "(**Oral**)"},   // remark optional
     "notes": "🏆 Some award",          // optional, rendered on its own line
     "links": {"paper": "https://...", "code": "https://...", "project": "https://..."}
   }
   ```
   - The generator auto-bolds **Tushar Nagarajan** (wraps in `<ins>`) and escapes `*` for kramdown.
   - Use `*` after a name (e.g. `"Tushar Nagarajan*"`) to mark equal contribution.
   - Placeholder/in-flight entries set `"venue": {"name": "???", "year": null}` and are **skipped** by the generator (see `create_publications.py:70-71`). Useful for tracking work-in-progress without rendering it.
2. Add the thumbnail to S3 (see "Assets / S3 bucket" below). The site reads it directly from S3.
3. Regenerate the table:
   ```bash
   python3 scripts/create_publications.py    # rewrites pages/research.md
   ```
4. **Never hand-edit `pages/research.md`** — it gets clobbered by the generator. Edits belong in `publications.json` or the templates inside `create_publications.py`.

### Update the bio / headshot / contact
Edit `pages/about.md` directly. Plain HTML+markdown, no generator. The headshot is `images/face.jpg`.

### Change the publication-table look
Templates live at the top of `scripts/create_publications.py` (`web_template`, `web_entry_template`, `extra_authors_template`). Layout CSS for the table is `.researchtable` in `css/main.scss`. The expand/collapse JS for long author lists lives in `_includes/misc.html`.

### Add a navigation menu
`_data/menu.yml` is empty — populating it would activate the loop in `_includes/nav.html`. Format the nav include expects:
```yaml
- title: About
  href: /
- title: Publications
  href: /#publications
  subcategories:
    - subtitle: 2025
      subhref: /#2025
```

### Local preview
Standard Jekyll workflow (no Gemfile is committed — `Gemfile`/`Gemfile.lock` are gitignored, regenerate locally):
```bash
bundle init && bundle add jekyll
bundle exec jekyll serve   # http://127.0.0.1:4000/
```
GitHub Pages builds `main` automatically on push — there is no Actions workflow in this repo.

## Assets / S3 bucket

The site loads paper thumbnails from a public S3 bucket — **do not change image URLs to local paths** unless we deliberately switch the source of truth.

- **Bucket:** `s3://tushar-n` (region: `us-east-1` based on the URL form)
- **Public-read on objects, listing denied** — anonymous `GET` works (that's how the site renders), but `aws s3 ls` requires credentials.
- **Layout:**
  ```
  s3://tushar-n/
    thumbnails/
      <stub>_<Conf><YY>.png  ← referenced from pages/publications.json as
                               https://tushar-n.s3.amazonaws.com/thumbnails/<stub>_<Conf><YY>.png
  ```
  **Naming convention:** `<stub>_<Conf><YY>.png` — e.g. `lawm_ICML26.png`, `plm_NeurIPS25.png`, `ego4d_CVPR22.png`. The stub is a short paper acronym (often the model name from the abstract); `<Conf>` mirrors `venue.name` from `publications.json` (case-preserved: `CVPR`, `NeurIPS`, `ICCV`, `ICLR`, `WACV`, `EMNLP`, `AISTATS`, `ACL`, `JBC`); `<YY>` is the 2-digit year. For workshop/special-track papers, use the main conference acronym (the qualifier lives in `venue.remark`). For under-review papers, use the *target* venue tag (e.g. `ICML26`) and keep `venue.year: null` in JSON so the generator hides them. New top-level prefixes are fine (e.g. `talks/`, `headshots/`) — the bucket isn't restricted to `thumbnails/`.

### Working with the bucket

Use the `aws` CLI directly. The local mirror lives in `./assets/` (gitignored).

**One-time install** — pipx keeps it isolated from any conda env, no sudo:
```bash
python3 -m pip install --user pipx && python3 -m pipx ensurepath
pipx install awscli
```

**Credentials** — IAM access key on the `tushar-n` bucket, stored in `.env` at the repo root (gitignored):
```
AWS_ACCESS_KEY_ID=AKIA...
AWS_SECRET_ACCESS_KEY=...
AWS_DEFAULT_REGION=us-east-1
```
Load it into the current shell before running `aws`:
```bash
set -a && source .env && set +a
```
(Alternative: `aws configure --profile tushar-n-site` and prefix commands with `AWS_PROFILE=tushar-n-site`.)

**Common commands:**
```bash
# List bucket contents
aws s3 ls s3://tushar-n/ --recursive --human-readable
aws s3 ls s3://tushar-n/thumbnails/

# Pull bucket -> local mirror
aws s3 sync s3://tushar-n/ ./assets/

# Upload a single new thumbnail
aws s3 cp ./assets/thumbnails/new_paper.png s3://tushar-n/thumbnails/new_paper.png

# Push local -> bucket (dry-run first; --delete is destructive, omit unless intended)
aws s3 sync ./assets/ s3://tushar-n/ --dryrun
aws s3 sync ./assets/ s3://tushar-n/
```

Newly uploaded objects inherit the bucket's default ACL — confirm a fresh URL is reachable anonymously before linking it from `publications.json`:
```bash
curl -I https://tushar-n.s3.amazonaws.com/thumbnails/new_paper.png    # expect HTTP 200
```

### Generating credentials (one-time, if you don't already have them)

In the AWS console for the account that owns the bucket:
1. **IAM → Users → Create user** (e.g. `tushar-n-site-sync`, no console access).
2. Attach an inline policy scoped to this bucket:
   ```json
   {
     "Version": "2012-10-17",
     "Statement": [
       {"Effect": "Allow", "Action": ["s3:ListBucket"], "Resource": "arn:aws:s3:::tushar-n"},
       {"Effect": "Allow", "Action": ["s3:GetObject", "s3:PutObject", "s3:DeleteObject"],
        "Resource": "arn:aws:s3:::tushar-n/*"}
     ]
   }
   ```
   Drop `s3:DeleteObject` if you want accidental `--delete` syncs to be impossible.
3. **Security credentials → Create access key** (use case: CLI). The secret is shown once — paste both halves into `.env` immediately.

When adding a new paper thumbnail:
```bash
cp ~/Downloads/new_paper.png assets/thumbnails/<short_name>.png
scripts/sync_assets.sh push --apply
# then add the publications.json entry pointing at the matching S3 URL and re-run the generator.
```

## Tooling / Python deps

No `requirements.txt` — the only Python in the repo is `scripts/create_publications.py`, which uses **stdlib only**. The deps below are for *maintenance tasks an agent might run* (extracting thumbnails from PDFs, S3 sync). Install on demand.

| Tool | Used for | Install |
| --- | --- | --- |
| `awscli` | Reading/writing the S3 bucket (see "Working with the bucket"). | `pipx install awscli` |
| `pymupdf` (`fitz`) | Extracting teaser figures from paper PDFs in `assets/papers/`. | `pip install pymupdf` (any env) |

To recreate a clean environment for these maintenance tasks:
```bash
pipx install awscli
pip install pymupdf      # in whatever Python env you're using
```

### Extracting a thumbnail from a paper PDF

Pattern used to mint the recent `lawm_ICML26.png` / `lacwm_ICML26.png` thumbnails. Two cases:

1. **Figure already exists as an embedded raster image** (most common — vector PDFs often embed photos/composites as PNG). Extract the raw bytes via `Document.extract_image(xref)` to preserve transparency, color profile, and DPI. PDFs typically store alpha as a separate **soft mask** (`smask`) — combine it back manually:
   ```python
   import fitz
   doc = fitz.open("assets/papers/<file>.pdf")
   page = doc[<page_idx>]
   xref = page.get_images(full=True)[<i>][0]
   info = doc.extract_image(xref)
   if info.get("smask"):
       img  = fitz.Pixmap(doc, xref)
       mask = fitz.Pixmap(doc, info["smask"])
       fitz.Pixmap(img, mask).save("assets/thumbnails/<stub>_<Conf><YY>.png")
   else:
       open("assets/thumbnails/<stub>_<Conf><YY>.png","wb").write(info["image"])
   ```
   **Don't** use `fitz.Pixmap(doc, xref).save(...)` for transparent figures — it drops the alpha mask.

2. **Figure is composed of vector elements + multiple images** (architecture diagrams, plots). Render the page region directly with `alpha=True`:
   ```python
   pix = page.get_pixmap(matrix=fitz.Matrix(4,4),
                         clip=fitz.Rect(x0, y0, x1, y1),
                         alpha=True)
   pix.save("assets/thumbnails/<stub>_<Conf><YY>.png")
   ```
   Use `page.get_text("blocks")` to find the caption block ("Figure N.") — the figure's bottom edge is just above its `y0`. Page coordinates are in PDF points (612x792 for letter); y=0 is at the top.

After saving locally, upload with `aws s3 cp assets/thumbnails/<name>.png s3://tushar-n/thumbnails/<name>.png` and verify with `curl -I https://tushar-n.s3.amazonaws.com/thumbnails/<name>.png`.

## Conventions / gotchas

- **`pages/research.md` is generated.** Always edit `publications.json` + re-run the script.
- **Author bolding is automatic** — never wrap `Tushar Nagarajan` in `<ins>` manually inside `publications.json`; the generator does it.
- The asterisk for equal contribution must be a literal `*` in JSON. The generator escapes it for kramdown (`\*`) on the way out.
- The "+N authors" expand/collapse depends on `_includes/misc.html` being included in the page (it loads via `default.html` → no extra wiring needed when editing `research.md` indirectly).
- `_layouts/post.html`, `_layouts/class.html`, `pages/news.md` are inherited from the upstream template (svmiller/steve-ngvb-jekyll-template, see README) and are not used by the live site. Safe to leave alone; clean up only if explicitly asked.
- The site has **no client-side JS framework, no build step beyond Jekyll, no package.json**. Keep it that way unless asked.
- `_config.yml` does not set `url:` or `description:`, so the head meta-description and `feed.xml` self-link are blank. Don't fix unless requested — Tushar may have left these intentionally minimal.
