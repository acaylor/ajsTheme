# ajsTheme

A modern, responsive Hugo theme designed for blogging, with built-in dark/light mode, accessible navigation, and clean code highlighting.

---

## Screenshot

![Theme Screenshot](docs/screenshot.png)

*Add your screenshot to `docs/screenshot.png`*

---

## Features
- Responsive design using Bootstrap 5
- Dark/Light/Auto color mode toggle
- Accessible navigation and skip links
- Customizable metadata and SEO tags
- Syntax highlighting for code blocks (Chroma)
- Easy-to-edit partials for header, footer, and metadata

---

## Installation
1. Add this theme to your Hugo site:
   ```sh
   git submodule add <repo-url> themes/ajsTheme
   ```
2. Set the theme in your `config.toml`:
   ```toml
   theme = "ajsTheme"
   ```

---

## Usage
- Place your content in the `content/` directory as usual.
- Customize navigation menus in your site config:
  ```toml
  [menu]
    [[menu.main]]
      name = "Home"
      url = "/"
      weight = 1
    [[menu.main]]
      name = "About"
      url = "/about/"
      weight = 2
  ```
- Add a site description and social/SEO params in `config.toml`:
  ```toml
  [params]
    description = "A modern Hugo blog theme."
    og_image = "/images/og-default.png"
    twitter_site = "your_twitter_handle"
  ```

---

## Customization
- Edit partials in `layouts/partials/` for header, footer, and metadata.
- Add or override CSS in `static/css/`.
- Add your favicon as `static/favicon.png` and Apple touch icon as `static/apple-touch-icon.png`.

---

## Testing
- Install Hugo, Node.js, and Go (for `htmltest`).
- Run `pnpm install` to install the HTML linter.
- Run `pnpm test` to build the example site, lint HTML, and check internal links.
- For manual review, run `hugo server --source exampleSite`.

### Updating Versions
- Node.js (LTS): check https://nodejs.org/dist/index.json for the newest `lts` release and update `.github/workflows/theme-tests.yml`.
- Go: check https://go.dev/dl/?mode=json for the newest `stable` release and update `.github/workflows/theme-tests.yml`.
- Hugo: check https://github.com/gohugoio/hugo/releases/latest and update `.github/workflows/theme-tests.yml`.
- HTML linter: run `pnpm view html-validate version` and update `package.json`.
- Link checker: run `go list -m -versions github.com/wjdp/htmltest` and update the install command in the workflow if desired.

---

## License
MIT
