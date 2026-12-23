# Prince Sharma — Portfolio

A clean, zero-JavaScript personal portfolio and matching resume built with pure **HTML5** and **CSS3**.

<p>
  <a href="./index.html"><img src="./assets/open-portfolio.svg" alt="Open Live Portfolio" height="44" /></a>
  &nbsp;
  <a href="./Prince_Sharma_Resume.pdf"><img src="./assets/view-resume.svg" alt="View Resume PDF" height="44" /></a>
</p>

> **Make the "Open Live Portfolio" button launch the running website:** GitHub's file viewer displays raw HTML instead of running it, so replace `./index.html` in the first link above with your live **GitHub Pages** (or **Vercel**) URL once enabled in **Settings → Pages → Source: GitHub Actions**.

## What's Inside

- [`index.html`](./index.html) — Main portfolio (Hero with At-a-Glance card, About, Education, Skills, Featured Projects Bento grid, Contact)
- [`resume.html`](./resume.html) — Matching web resume with seamless **Portfolio ↔ Resume** switcher, print styles, and PDF download
- [`style.css`](./style.css) — Light, high-contrast slate & navy theme with responsive layouts and reduced-motion support
- [`Prince_Sharma_Resume.pdf`](./Prince_Sharma_Resume.pdf) — Single-page printable PDF resume
- [`.github/workflows/pages.yml`](./.github/workflows/pages.yml) — Automatic GitHub Pages deployment workflow
- [`.nojekyll`](./.nojekyll) — Disables Jekyll processing for clean static serving

## One-Time Setup for Direct Run from GitHub

1. Push to `main`:
   ```bash
   git push origin main
   ```
2. On GitHub, open **My-Portfolio → Settings → Pages** and set **Source** to **GitHub Actions**.
3. Copy the live URL GitHub shows after the deploy finishes (~1 minute), then paste it into:
   - The `href="..."` of the **Open Live Portfolio** button at the top of this `README.md`
   - Your repo's **About → Website** field (gear icon on the right side of the repo page)

## Run Locally

No build tools or dependencies required:

```bash
open index.html
```

## Contact

- **Email:** [itsprince752@gmail.com](mailto:itsprince752@gmail.com)
- **GitHub:** [github.com/PrinceCodes07-eng](https://github.com/PrinceCodes07-eng)
- **LinkedIn:** [linkedin.com/in/prince-sharma-56397a421](https://www.linkedin.com/in/prince-sharma-56397a421)
