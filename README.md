# Thamod Thisara — Portfolio

Version 3 upgrades the earlier static portfolio using the supplied Bolt export as a visual reference. The actual Bolt source and bundled site were inspected and rendered locally. This version keeps the existing HTML/CSS/JavaScript codebase rather than copying the React/Vite project, with a new near-black / cyan editorial design, a large rectangular original portrait, an engineering principles section, a bento skills layout and enhanced motion. There are no runtime dependencies or paid services. The original Bolt project had a CV notice rather than a download; this version includes the previously sanitized public CV.

## Motion and visual features

- Animated gradient name, floating portrait badges, rotating orbital rings, particle field, ambient lighting and cursor spotlight.
- Rotating specialization text, count-up highlights, staggered viewport reveals, technology marquee and scroll progress.
- Project-specific visual accents, animated illustrative charts and scanning effects, cursor spotlight and subtle 3D card hover.
- Accessible native case study dialogs, responsive navigation, pause-motion control and system reduced-motion support.
- No fake project screenshots or invented client metrics; conceptual visuals are labeled.

The live Bolt website was not accessible from the environment; the supplied ZIP's bundled website was used instead. The upgraded project is not an exact copy of Bolt or a React port.

## Run locally

Install Node.js 22 or 24 (or a supported Node.js release >=20), extract the ZIP and open this folder in VS Code. In the terminal:

```sh
npm ci
npm run dev
```

Open http://localhost:5173. For a production build:

```sh
npm test
npm run build
npm run preview
```

## Deploy to Vercel

1. Create a GitHub repository and push this folder (not the outer ZIP or `dist`).
2. In Vercel choose Add New > Project and import the repository.
3. Use Framework Preset **Other**. Build command `npm run build`, output directory `dist`, install command `npm ci`. The included `vercel.json` defines build and output settings. No environment variables are needed.
4. Deploy and verify the production URL, CV download, contact links, mobile layout and case studies.
5. After choosing a permanent domain, add a canonical URL and absolute Open Graph image URL in `public/index.html`, and a sitemap for the chosen domain if desired.

You can alternatively upload the generated `dist` folder through Vercel Drop where supported.

## Edit content

- `src/data.js`: projects, experience, skills and education.
- `public/index.html`: hero, biography, contact, SEO and links.
- `src/styles.css`: theme, responsiveness, CSS animations and reduced-motion support.
- `src/main.js`: filters, case study dialog, navigation, copy-email and reveal behavior.
- `public/assets/profile.webp`: original photo.
- `public/assets/Thamod-Thisara-CV.pdf`: public CV; third-party references and personal phone removed. Review before publishing.

The six project illustrations are conceptual, not real screenshots. Project technology component diagrams are illustrative, not verified production architectures. The forecasting improvement is a team/project achievement as reported in the CV. Confirm that project descriptions are approved for public disclosure. Email uses mailto rather than an unconfigured contact backend. LinkedIn and GitHub URL targets were taken from the CV's actual PDF hyperlinks; external account availability was not tested.

## Verification

Production build, JavaScript syntax and automated content/asset tests passed. Chromium preview tests with inlined copies of the built assets passed for 320/390/768/1024/1440/1920 px widths, all five project filters, all six case study dialogs, Escape close and mobile menu; no JS page errors. The environment blocked browser navigation to local HTTP URLs, so actual hosted loading, clipboard on a secure origin and PDF download through HTTP were not browser-tested. Verify those on Vercel. No Lighthouse/WCAG certification or deployed URL is claimed.
