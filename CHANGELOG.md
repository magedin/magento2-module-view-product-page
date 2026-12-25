# Changelog

All notable changes to the `MagedIn_ViewProductPage` module are documented in this file.

## [Unreleased]

### Fixed

- A product saved in "All Store Views" was saved in the default store view. The button changed the store of the
  product used by the edit form. Values already saved in the default store view by earlier versions are kept: see
  "Troubleshooting" in the README.
- The address was written in the page without escaping. With transliteration of URL keys turned off, an apostrophe
  in the URL key stopped the button from working, and a crafted URL key could run a script in the admin when the button was clicked.
- When store views share the same address, the button opened the default store view instead of the selected one.
- A product sold only in another website opened a "page not found".
- The button was shown for products not saved yet, with an address of the admin.
- The storefront received the address of the admin when the button was clicked, so its analytics scripts could read
  the secret admin path.
- The button opened a "page not found" for a product without a saved visibility, such as an incomplete import.
- An error when the installation has no default store view.

### Changed

- The button is disabled, with the reason in the tooltip, when the storefront would answer "page not found".
- The tooltip tells which store view will be opened.
- The constructor of the button class has other parameters. A class that extends it and has its own constructor must
  be updated. `getProductUrl()` still works for plugins and child classes.

- The license in `composer.json` is OSL-3.0, as in `LICENSE.txt`. It said "proprietary" by mistake.

### Added

- Unit tests.

## [1.0.1] - 2025-01-22

- Updates to `composer.json` and to the coding standard workflow.
