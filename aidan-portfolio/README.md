# Aidan’s portfolio

A small, responsive, deep-blue early-web portfolio. Plain HTML and CSS: no dependencies, tracking, build step, or JavaScript. Includes Home, Projects, Blog, Contact, one starter article, and a 404 page. All assets are local SVG illustrations.

## Preview on your Mac

Open Terminal inside this folder and run:

```sh
python3 -m http.server 8000 --directory public
```

Open http://localhost:8000. Use the server rather than double-clicking HTML files because links start at the site root.

## Deploy to Vercel

1. Unzip this folder and upload its CONTENTS to a new GitHub repository (vercel.json should be at the repository root, alongside public/).
2. At https://vercel.com/new import that repository.
3. Choose Framework Preset **Other**. No Build Command is needed. Set Output Directory to **public** if it is not already filled in from vercel.json.
4. Click Deploy. Vercel will provide a website address. Later commits to your production branch update the site.

Alternatively, if Node.js is installed, run `npx vercel` from this folder and follow the prompts; use `npx vercel --prod` for production.

## Personalize before publishing

- Edit the intro in public/index.html.
- Replace the starter project content in public/projects.html and the corresponding homepage summaries. SVG previews are illustrations, not screenshots of actual projects.
- Add your email and social URLs to public/contact.html. Example: `<a href="mailto:YOUR_EMAIL">Email me</a>`. There is no form backend and no invented contact information.
- Replace or remove public/blog/hello-world.html: it is explicitly labeled sample writing, not an article you have published.
- Update footer text in the HTML files as needed.

## Add a blog post

1. Copy public/blog/hello-world.html to public/blog/my-post.html.
2. Edit the title tag, meta description, article headline, and article text. Remove the sample-copy notice. Add a real date, for example `<time datetime="2026-12-24">December 24, 2026</time>`.
3. Add a link and summary to public/blog/index.html. Optionally add it to the homepage too.
4. Commit and push to redeploy.

Blog editing is file-based; there is no CMS or private editing dashboard. Each page works without JavaScript. Shared navigation/footer markup is repeated in each HTML file, so edit it in every page if changing the navigation.

## Files

- public/index.html — Home
- public/projects.html — Projects
- public/contact.html — Contact
- public/blog/index.html — Blog index
- public/blog/hello-world.html — Starter article
- public/assets/style.css — all styling and responsive layouts
- public/assets/*.svg — lightweight editable artwork
- vercel.json — Vercel configuration

Main palette: deep blue #173b70, navy #102b51, ivory #faf8f0. Mobile navigation wraps into a horizontal row. Keyboard users have visible focus outlines and a skip link. No external fonts or services are loaded.
