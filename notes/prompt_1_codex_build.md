# Prompt for Codex: build and deploy my portfolio site

You are helping me, Nicola Marques, turn a one-page draft portfolio into a proper, deployable personal portfolio website. I'm not a developer: explain each step in plain language, tell me exactly which commands to run and where, and check with me before anything that costs money or can't be undone (buying a domain, deleting files, changing DNS).

## 1. What I'm building and why

A fast, polished, single-page portfolio for a **creative producer and project manager**. It's the link I'll send with job applications for creative production, creative operations and project management roles (remote or Lisbon-based). Hiring managers should understand in under 10 seconds: what I do, the scale I've worked at, the brands, and that I run my own business.

The story in one line: ten years turning briefs into delivered campaigns, from award-winning work at SingleFrame Studios to building my own profitable business, Via Vinho.

## 2. Files in this folder

- `portfolio_reference.html`: the current draft (self-contained HTML/CSS/JS). Use it as the content and design reference. Keep its look and spirit, but rebuild it properly.
- `vvos.png`: screenshot of VVOS, the operations software I built for Via Vinho. Supplier names and the URL are already blurred. Use it as is, and never "unblur" or recreate the hidden parts.
- `assets/work/`: I'll add campaign stills here myself, named after each project slug (for example `the-rings-of-power.jpg`). **Don't download or scrape images from any website.** If an image is missing, show a tasteful coloured placeholder frame (the colours are in the reference file) so the site still looks finished.

## 3. Tech and deployment

- **Keep it simple:** plain HTML, CSS and a little vanilla JavaScript. No framework, no build step, unless you give me a very good reason first.
- Keep all project content in **one data file** (`content.js` or `content.json`), so I can add or edit a project without touching the layout.
- Set up a **Git repo** and deploy to **Vercel** (I already have an account) from GitHub, so every push updates the live site. Walk me through connecting GitHub to Vercel step by step.
- Optional later: a custom domain (e.g. nicolamarques.com). Explain the steps and costs, but don't buy anything.

## 4. Two versions of the page (important)

1. **Main site (`/`)** with a contact section: email `marques.nicola@gmail.com` and LinkedIn `linkedin.com/in/nicola-marques`.
2. **Upwork-safe version (`/work`)**: identical, but with **no contact details or contact links at all** (no email, no LinkedIn, no phone), because Upwork forbids sharing contact info before a contract. Drive both from the same content, with a single setting that hides contact details.

Never put my phone number anywhere.

## 5. Page structure

1. **Hero:** name, role ("Creative producer & project manager"), a short intro, a film-strip "contact sheet" of the campaigns (each frame links to its case study), then four headline stats.
2. **Selected productions:** a card per project with title, client, my role, one big scale or award line, a short description, and a link (or several links).
3. **Businesses I built:** SingleFrame Studios and Via Vinho cards, plus the VVOS screenshot with its caption.
4. **Recognition:** awards list.
5. **Contact** (main site only) and a short footer line: "Open to creative production, creative operations and project management roles, remote or Lisbon-based."

## 6. Content: use exactly these facts, and don't invent anything

**Intro:** Ten years turning briefs into delivered campaigns. Co-founder and Head of Production at SingleFrame Studios (Lisbon / London), producing campaigns for Prime Video, Paramount+, TikTok and Essie. Now founder of Via Vinho, a profitable private wine-experience business in Lisbon, run on software I built.

**Headline stats:** 5,000+ assets in one campaign · 21 locations in one launch · up to 50 artists & freelancers coordinated · £850K largest single campaign budget.

**Projects** (title · client · my role · big line · description · link):
1. The Rings of Power · Prime Video · Head of Production · 5,000+ assets across 21 locations · Character-led out-of-home and digital launch across Europe, including a 180-metre, to-scale outdoor piece. 27 artists across 7 countries. · https://www.singleframe.co.uk/work/the-rings-of-power
2. The Boys · Prime Video · Production lead, team of 5 · Silver Clio · Large-scale European season launch with comic-style artwork, oversized formats and a party-style activation in capital cities. · https://www.singleframe.co.uk/work/the-boys
3. Reacher · Prime Video · Lead Producer · 7 → 15 locations, nearly 2,000 assets · European launch built from two supplied artworks with bespoke CGI. It performed so well the rollout doubled from 7 to 15 locations. · https://www.singleframe.co.uk/work/reacher
4. Star Trek: Picard · Paramount+ · Head of Production · £850K campaign · A custom 3D campaign system built from a single image, including an anamorphic 3D dogfight billboard (an optical illusion) for a Nordics takeover. · https://www.singleframe.co.uk/work/star-trek-picard
5. Star Trek 60 · Paramount+ · Freelance producer, 2026 · King's Cross takeover · 60th-anniversary artwork for a station takeover in London: starship corridor walls and transporter-style pillars. · https://www.singleframe.co.uk/work/star-trek-60
6. TikTok campaigns · TikTok · Production · Two Gold NYX Awards · Award-winning social and digital campaigns for TikTok. · Links (Instagram): https://www.instagram.com/p/CxcrtP9inxm/ , https://www.instagram.com/p/Cxv44A1ijBU/ , https://www.instagram.com/p/CxF4yeGqsRh/ , https://www.instagram.com/p/Cwhjt4CIj3O/ , https://www.instagram.com/p/CuCBDjAqHS5/
7. The Tomorrow War · Amazon Studios, with agency SMALL · VFX Producer · Ad of the Day · Adweek mention · Nordic billboards pairing famous landmarks today with their destruction in 2051. · https://www.singleframe.co.uk/work/the-tomorrow-war (press: https://adsofbrands.net/en/news/ad-of-the-day-small-reimagines-famous-landmarks-after-alien-invasion/2259)
8. Essie · Essie · VFX Producer · 30-second TV commercial · VFX production for a 30-second TVC. · https://www.singleframe.co.uk/work/essie

**Businesses:**
- SingleFrame Studios · Co-founder & Head of Production · Lisbon / London · Grew from VFX producer to co-founder of the studio, owning the production pipeline, resourcing, budgets and client delivery across creative, VFX, editing and accounts. · https://www.singleframe.co.uk/
- Via Vinho · Founder & Operations Lead · Lisbon, since 2024 · Built a private wine-experience company into a profitable business: product design, pricing, estate partnerships, marketing, the booking funnel and on-the-day delivery across four wine regions. · https://viavinho.net/
- VVOS caption: VVOS, the Via Vinho Operating System: operations software I built with AI-assisted tools to run suppliers, experiences, tours, bookings, quotes, events and analytics in one place. Supplier names blurred.

**Recognition:** Silver Clio (Prime Video, The Boys) · Two Gold NYX Awards (TikTok campaigns) · Adweek honourable mention (Prime Video, The Tomorrow War) · Ad of the Day (Ads of Brands, The Tomorrow War).

**Still to confirm (keep as editable placeholders in the content file, clearly marked TODO):**
- Proper titles for the 5 TikTok Instagram posts (currently "Post 1–5").
- My title on Star Trek 60 (currently "Freelance producer").
- The Essie case-study link: the SingleFrame page currently shows text about a different client. Flag it and keep the link easy to swap.
- An optional press detail about The Tomorrow War. Only add it once I give you a source link.

## 7. Design direction

- **Concept:** a producer's contact sheet. Film-strip frames, slate-style labels, big delivery numbers. The numbers carry the story.
- **Type:** Archivo (700–800) for headings, Source Sans 3 for body (Google Fonts).
- **Colour:** white ground, near-black ink, deep claret accent (#8a1c2e; brighter #e0566d in dark mode), soft grey cards. Support light and dark mode via `prefers-color-scheme`.
- **Upgrade the draft:** use real campaign stills in the film strip and cards when I add them. Hover states that make the work feel tangible. One subtle entrance animation at most, switched off under `prefers-reduced-motion`.
- Mobile first: it must look great at 360px wide, with no horizontal scroll (apart from the film strip, which swipes and also has arrow buttons and keyboard support).

## 8. Quality bar (check before telling me it's done)

- Accessibility: semantic HTML, alt text on every image, visible focus states, 44px tap targets, good colour contrast in both modes.
- Performance: images in WebP/JPEG at sensible sizes, `loading="lazy"` below the fold, width/height set to avoid layout shift. Aim for Lighthouse 90+ across the board.
- SEO and sharing: title, meta description, Open Graph and Twitter card tags (share image `og-image.jpg`, which I'll add), favicon.
- External links open in a new tab with `rel="noopener"`.
- `/work` contains **zero** contact details. Search the built output for "@", "linkedin" and "mailto" to prove it.
- No facts beyond section 6. If something seems missing, ask me rather than filling the gap.

## 9. How to work with me

1. Start by proposing the folder structure and a short plan. Wait for my OK.
2. Build it, then tell me how to preview it locally (exact command).
3. Walk me through GitHub + Vercel deployment step by step.
4. Finish with a short "how to add a new project" guide: which file to edit and what to paste.
