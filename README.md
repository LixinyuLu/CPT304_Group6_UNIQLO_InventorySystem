# UNIQLO Inventory Management System

[![CI](https://github.com/YOUR_GITHUB_USERNAME/YOUR_REPO_NAME/actions/workflows/ci.yml/badge.svg)](https://github.com/YOUR_GITHUB_USERNAME/YOUR_REPO_NAME/actions/workflows/ci.yml)
[![codecov](https://codecov.io/gh/YOUR_GITHUB_USERNAME/YOUR_REPO_NAME/branch/main/graph/badge.svg)](https://codecov.io/gh/YOUR_GITHUB_USERNAME/YOUR_REPO_NAME)

A browser-based inventory management system for UNIQLO products. Built with jQuery, DataTables, and Bootstrap — no build step required.

## Features

- Add, edit, and delete inventory items
- Import / export data via `.db` files
- Persistent storage via `localStorage` (with cookie consent)
- English / Chinese (中文) i18n support
- Privacy-compliant: Cookie consent banner + Privacy Policy page

## Getting Started

Open `index.html` directly in your browser (no server needed).

## Development

```bash
# Install dev dependencies
npm install

# Run tests
npm test

# Run tests with coverage report
npm run test:coverage
```

Coverage reports are generated in the `coverage/` folder.

## Project Structure

```
index.html          Main application
privacy.html        Privacy Policy page
src/
  i18n.js           Internationalisation module (i18next)
  utils.js          Pure utility functions
i18/
  en.json           English translations (reference)
  zh.json           Chinese translations (reference)
tests/              Vitest test files
assets/             CSS, JS, font, and image assets
.github/workflows/  GitHub Actions CI (test + Codecov upload)
```

## Coverage

Unit tests cover `src/utils.js` and `src/i18n.js`.
Coverage is uploaded to [Codecov](https://codecov.io) on every push to `main`.

## Privacy

This application stores data locally in the browser using `localStorage`.
No data is sent to any server. See [privacy.html](privacy.html) for the full policy.
