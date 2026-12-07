# DP—DTH Living Records

A curated archive of critical writing from BA (Hons) Design Practice, NAFA-UAS.
It's a static site: no build step and no server. GitHub Pages serves the files exactly as they are.

```
index.html        the website (you rarely need to touch this)
writings.json     the archive: every writing, plus which ones are featured
texts/            optional full texts, one .md file per writing
images/           optional figures used inside full texts
```

---

## 1. Put it online (one time)

1. Create a **public** repository on github.com, e.g. `dp-dth`.
2. Click **Add file → Upload files** and drag in everything from this folder, including `.nojekyll`. Then click **Commit changes**.
3. Go to **Settings → Pages**. Under *Build and deployment*, choose **Deploy from a branch**, then **main** and **/(root)**, and click **Save**.
4. After a minute or two the site is live at `https://<your-username>.github.io/dp-dth/`.

### Use your own domain (dp-dth.art)
1. In **Settings → Pages → Custom domain**, type `dp-dth.art` and save. GitHub adds a `CNAME` file for you.
2. At your domain registrar, replace the old website records with GitHub's:
   - four **A** records for `@`: `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - one **CNAME** record for `www` → `<your-username>.github.io`
3. When the domain check passes, tick **Enforce HTTPS**.

If you stay on the github.io address instead, change the `canonical` and `og:url` lines near the top of `index.html` to that address.

---

## 2. Add a new writing (every time)

Everything happens on github.com in your browser. Every change goes live about a minute after you commit.

### Step A: add the entry to `writings.json`
Open `writings.json`, click the pencil (Edit) icon, and add a new block at the top of the `"writings"` list:

```json
{
  "id": "short-unique-name",
  "title": "Title of the Essay",
  "author": "Student Name",
  "date": "2027-01-20",
  "mode": "Reflection",
  "form": "Essay",
  "words": 1100,
  "summary": "Two or three sentences shown on the cards and at the top of the reading page.",
  "sections": ["Optional", "list of", "section headings"],
  "tags": ["public space", "craft"],
  "original": "",
  "text": "texts/short-unique-name.md"
},
```

| Field | What to put |
|---|---|
| `id` | lower-case letters, numbers and hyphens only, and never used before. It becomes the share link: `…/#w-short-unique-name` |
| `date` | `YYYY-MM-DD` |
| `mode` | exactly one of `Manifesto`, `Reflection`, `Research essay` (these drive the filters) |
| `form` | anything: Essay, Poem, Dialogue, Vignettes… |
| `original` | a link to the piece elsewhere (must start with `https://`), or `""` |
| `text` | path to the full text file, or `""` to show only the summary and outline |
| `hidden` | optional: add `"hidden": true` to take a piece off the site without deleting it |

**Watch the commas.** Each `{ … }` block is followed by a comma, except the last one in the list. If the page says *"writings.json has a formatting mistake"*, a missing or extra comma or quote is almost always the cause. Paste the file into jsonlint.com to find the line.

### Step B: add the full text (optional)
1. Open the `texts` folder, then **Add file → Create new file**.
2. Name it to match the entry's `text` field, e.g. `short-unique-name.md`.
3. Paste the essay. Formatting rules are in `texts/_TEMPLATE.md`: a blank line between paragraphs, `#` for headings, `>` for quotes, and single line breaks kept for poems.
4. For figures, upload the images to `images/<id>/` and reference them as `![Caption](images/<id>/file.jpg)`. They display in greyscale to match the zine look.

### Step C: feature it (optional)
At the top of `writings.json`, edit the `site` block:

```json
"site": {
  "note": "This term: what happens to a design after it leaves the studio.",
  "featured": ["short-unique-name", "under-the-gaze", "lines"]
}
```

`featured` lists the ids shown as front cards, in that order. If it's empty, the three newest pieces are shown. `note` is the line under the cards.

### Step D: share
Open the piece on the site, click **Copy share link**, and paste it into the cohort chat.

---

## 3. Cohort responses (optional, via Giscus)

Responses are switched off by default. To turn them on (students need a free GitHub account to post):

1. In the repository, go to **Settings → General → Features** and tick **Discussions**.
2. Install the Giscus app: https://github.com/apps/giscus (give it access to this repository only).
3. Go to https://giscus.app, enter your repository, and choose a category (e.g. *General*). Scroll to the generated script and copy four values: `data-repo`, `data-repo-id`, `data-category`, `data-category-id`.
4. In `index.html`, find the line `const GISCUS = { repo: "", …}` near the start of the last `<script>` and fill in those four values.

Each writing then gets its own discussion thread, which you can moderate from the repository's **Discussions** tab.

---

## Notes
- **Preview before committing.** Opening `index.html` straight from your computer won't load the writings, because browsers block that. Preview on the live site, or run `python3 -m http.server` in this folder and open `http://localhost:8000`.
- **Consent.** Students' names and work are public on this site. Confirm with each student before featuring them.
