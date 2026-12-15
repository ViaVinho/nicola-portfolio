# Nicola Marques portfolio

## Preview locally

From the workspace root, run:

```sh
python3 -m http.server 8000
```

Open `http://localhost:8000` for the main page or `http://localhost:8000/work/` for the Upwork-safe page. Stop the server with Ctrl+C.

Campaign stills go in `assets/work/` as `<project-slug>.jpg` (for example `the-rings-of-power.jpg`). Missing stills show the colour frame. Add `og-image.jpg` (1200×630 recommended) and `favicon.ico` at the root when ready.

## Add a project

Edit `content.js` and add an object to the `projects` array. Copy this shape, replace the sample values, and use a unique slug for the image filename and section anchor:

```js
{slug:"project-slug",title:"Project title",client:"Client",role:"Your role",scale:"Scale or award",description:"Short project description.",url:"https://example.com/case-study",color:"#3b2f1e"}
```

For social links, use `links:["https://…"]` and matching `labels:["Post title"]` instead of `url`. Keep contact information in the bottom of `content.js`; `/work/` hides the contact section from the shared layout.

## GitHub and Vercel

1. Create an empty GitHub repository under your account (do not add a README or license; this folder already has them).
2. In this folder, run `git remote add origin https://github.com/YOUR-USERNAME/YOUR-REPOSITORY.git`, replacing the URL with the one GitHub shows.
3. Run `git add .`, `git commit -m "Build portfolio site"`, then `git push -u origin main`.
4. In Vercel, choose **Add New → Project**, import that GitHub repository, and keep the framework preset as **Other**. Leave build command and output directory blank; deploy the repository root.
5. After deployment, future commits pushed to `main` trigger a new deployment. Vercel may ask you to authorize access to the repository.

No custom domain is configured here. A domain can be purchased separately from a registrar at its listed annual price, then added in the Vercel project’s **Settings → Domains**; follow Vercel’s displayed DNS instructions only after deciding to use the domain.
