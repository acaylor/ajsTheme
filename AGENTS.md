# Repository Guidelines

## Project Structure & Module Organization
- `layouts/` contains Hugo templates and partials (e.g., `layouts/partials/` for header/footer/metadata).
- `static/` holds theme assets like CSS, images, and icons (e.g., `static/css/`, `static/favicon.png`).
- `archetypes/` defines content front matter defaults for new pages.
- `config.toml` and `theme.toml` provide theme metadata and example configuration.

## Build, Test, and Development Commands
- `hugo server` runs a local preview with live reload; use this when iterating on layouts or styles.
- `hugo` builds the static site output for a parent Hugo project that consumes this theme.
- This repository does not include a test runner or build pipeline beyond Hugo itself.

## Coding Style & Naming Conventions
- Use two-space indentation in HTML templates and consistent TOML formatting.
- Keep partials small and named by purpose (e.g., `layouts/partials/header.html`).
- Asset filenames should be lowercase with hyphens (e.g., `og-default.png`).

## Testing Guidelines
- No automated tests are configured in this theme.
- Validate changes by running `hugo server` in a parent site and checking layout, navigation, and color modes.

## Commit & Pull Request Guidelines
- Commit messages in history are short, imperative, and title-cased (e.g., "Refactor theme structure and enhance features").
- Keep commits scoped to one logical change and include context in the body if the change is non-trivial.
- PRs should include a short description, screenshots for UI changes, and steps to verify locally.

## Configuration & Usage Tips
- Theme selection lives in a parent site `config.toml`:
  ```toml
  theme = "ajsTheme"
  ```
- Navigation and SEO settings are configured via `params` and `menu` in the parent site config.
