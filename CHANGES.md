# Changelog

## 3.1.3

- Add a "test" link in the settings to check whether the entered URL works
- Update dependencies

## 3.1.2

- Fix instances using a custom port (e.g. local IPs) not working in Firefox

## 3.1.1

- Fix English localization for a few strings

## 3.1.0

- Ported to TypeScript
- Redesign settings page
- Fix Firefox compatibility
- Fix selecting the add-on in the sidebar in Firefox
- Host permissions are optional again
- Fix a few smaller bugs

## 3.0.1

- Fixed i18n thanks to an upstream bug that got fixed in Chrome 100

## 3.0.0

- Use Manifest v3

## 2.2.0

- "Open in sidebar" option (Firefox-only)
- Open page or sidebar added to context menu

## 2.1.0

- Added German translation

## 2.0.0

- Rebuilt from the ground up
- Better options page and save-handling (e.g. API key is saved once instead of hashing everytime)
- Chromium is supported through a polyfill

## 1.1.0

- Reduce needed permissions, now asks for them at runtime
- More error handling

## v1.0.1

- Fix unread counter when there are no new articles

## v1.0.0

- Based on https://github.com/wshanks/miniflux-checker
- Changed to use FreshRSS
