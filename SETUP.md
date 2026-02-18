# MarjorieJAdler — Site Setup (Netlify + Comments)

This is a static portfolio site (HTML/CSS/JS) designed to be deployed on **Netlify**.
It includes:
- Photography gallery (50 placeholders, easy to replace with your own images)
- Writing + Itineraries (JSON-driven)
- **Comments on photos and posts** via **Giscus** (GitHub Discussions)

---

## 1) Quick local preview (recommended)
Because the site loads JSON via `fetch()`, open it with a local server (not by double-clicking HTML).

### Option A: Python
From the project folder:
```bash
python3 -m http.server 8080
```
Then visit:
- http://localhost:8080

### Option B: Node
```bash
npx serve .
```

---

## 2) Deploy to Netlify (recommended path)
1. Create a new GitHub repo (e.g. `marjoriejadler`).
2. Upload these files to the repo.
3. In Netlify:
   - **Add new site → Import from Git**
   - pick the repo
   - Build command: *(leave blank)*
   - Publish directory: `/`

Netlify will deploy the site automatically on each push.

---

## 3) Turn on comments (Giscus)
Giscus stores comments in **GitHub Discussions** (spam-resistant and easy to moderate).

### Steps
1. In your GitHub repo:
   - Settings → General → Features
   - Enable **Discussions**
2. Install/configure Giscus:
   - Go to https://giscus.app
   - Select your repo
   - Choose **Discussion Category** (create one named “Comments” if needed)
   - Choose mapping: **Specific term** (works with this site)
3. Giscus will show you values like:
   - `data-repo`
   - `data-repo-id`
   - `data-category`
   - `data-category-id`

### Put those values here
Open: `assets/config.js` and replace the `REPLACE_ME` values.

Example:
```js
window.GISCUS = {
  repo: "MarjorieJAdler/marjoriejadler",
  repoId: "R_kgDO...",
  category: "Comments",
  categoryId: "DIC_kwDO..."
};
```

Deploy again. Comments will appear under every photo, post, and itinerary.

---

## 4) Replace placeholder photos with your own
Current images live in:
- `images/placeholders/01.svg` … `50.svg`

### Recommended way to add your photos
1. Create a folder: `images/photos/`
2. Put your images there (e.g. `images/photos/paris-01.jpg`)
3. Update `data/photos.json` entries:
   - `"image": "images/photos/paris-01.jpg"`
   - update title/caption/location/date/tags

### Tip for performance
Export images around:
- **2000–2800px** wide (JPEG quality ~75–85)
This keeps pages fast and Netlify-friendly.

---

## 5) Add new writing or itineraries
- Writing: edit `data/posts.json`
- Itineraries: edit `data/itineraries.json`

Each item is a JSON object. Keep the `id` unique.

---

## 6) Contact form (Netlify Forms)
`contact.html` already contains a Netlify form.
After deployment, Netlify will detect it automatically.
You can configure notifications in your Netlify dashboard:
- Site settings → Forms → Form notifications

---

## Want a nicer editing workflow?
If you want “add photos + posts in a browser” (no JSON editing), we can add Netlify CMS/Decap later.
