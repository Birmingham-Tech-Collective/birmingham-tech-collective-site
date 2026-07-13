# Birmingham Tech Collective

Website for Birmingham Tech Collective CIC — a community-led initiative supporting tech education and access across Birmingham.

## Stack

Pure HTML5, CSS, and vanilla JavaScript — no build step, no dependencies.

- **Fonts:** Epilogue & DM Mono via Google Fonts
- **Forms:** [Web3Forms](https://web3forms.com) (contact form)
- **Hosting:** GitHub Pages

## Pages

- `index.html` — Home
- `what-we-do.html` — What we do
- `the-platform.html` — The platform
- `for-students.html` — For students
- `for-funders.html` — For funders & partners
- `about.html` — About
- `contact.html` — Contact
- `accessibility.html`, `privacy.html` — supporting pages

## Development

No build process is needed. Open any `.html` file directly in a browser, or use a local dev server:

```bash
# Python (built-in)
python -m http.server 8080

# Node (if installed)
npx serve .
```

## Deployment

The site is served directly by GitHub Pages from the `main` branch — there is no build step or deploy workflow. Pushing to `main` updates the live site.

**First-time setup:**
1. Go to **Settings → Pages** in your GitHub repo
2. Set **Source** to `Deploy from a branch`, branch `main` / root

## Before launch

- [x] Replace the FormSpree placeholder in [`contact.html`](contact.html) with a real form ID (Web3Forms)
- [x] Add the CIC company registration number to the footer in all HTML files (17200561)

## Code style

Formatting is handled by [Prettier](https://prettier.io) (config in [`.prettierrc`](.prettierrc)) and editor settings are in [`.editorconfig`](.editorconfig). Install the Prettier extension for your editor to auto-format on save.
