# MagedIn View Product Page for Magento 2

Sales text for the product page. It is based on the current code, which is not released yet: its code, documentation and tests. Prices, support terms and license terms are not here: they are defined on the website.

## Name and promise

- Name on the sales page: **MagedIn View Product Page for Magento 2**
- SKU: `MGD-M2XF-PRD-VIEWPRODUCT` (suggested)
- Module name: `MagedIn_ViewProductPage`
- Composer package: `magedin/module-view-product-page`
- Promise: **Open the product in the store with one click from the admin.**

## The problem and who has it

You edit a product and want to see it as the customer does. Magento has no link to it, so you go to the store and search for the product, every time.

- Teams that edit products every day.
- Stores with several store views.

## Features and benefits

- A "View on Storefront" button in the product edit page, which opens the product in a new tab.
- Follows the store view that you selected in the form.
- When the page would not open, the button is disabled and says why: product disabled, not visible, not in the website, or store view disabled.
- In English and Brazilian Portuguese.

## How it works

1. Edit a product.
2. Select a store view, if you want a specific one.
3. Click View on Storefront.

## Settings and defaults

There are no settings.

## What people see

**Customer:** Nothing.

**Admin:** The button in the product edit page.

## Luma and Hyvä

Works with any theme. The extension changes only the admin.

## Requirements and tested versions

- Magento 2.3.7 or newer and PHP 7.4 or newer.

Tested: Magento Open Source 2.4.9 and 2.4.8-p5 with PHP 8.4, and 2.4.7-p10 with PHP 8.3.

Also tested on Adobe Commerce 2.4.9, and on Adobe Commerce 2.4.9 with B2B 1.5.3, in production mode: the button in the product page of the admin.

Not tested: the latest fixes on 2.4.8 and 2.4.7, production mode on 2.4.8 and 2.4.7, PHP 7.4.

## Installation and update

```
composer require magedin/module-view-product-page
bin/magento module:enable MagedIn_ViewProductPage
bin/magento setup:upgrade
bin/magento setup:di:compile
bin/magento cache:clean
```

In production mode, also run `bin/magento setup:static-content:deploy` before cleaning the cache.

**Before an update:** Until version 1.0.1, a product saved in "All Store Views" was saved in the default store view. The values saved there still have priority. The README says how to correct them.

## Limits

- It shows the product as it was last saved. Save before you open it.
- It is only in the product edit page, not in the grid.

## Questions and answers

**How much does it cost?** The extension is free, with the OSL-3.0 license.

**Why is the button disabled?** Hold the mouse over it to read the reason.

## SEO

- Title: View Product Page Button for Magento 2 | MagedIn
- Description: A free button in the Magento 2 product edit page that opens the product in the store, in the store view that you selected.
- Short description: A free extension that opens the product in the store from the product edit page, in the right store view.

## What changed in the next version

- Fixed: a product saved in "All Store Views" was saved in the default store view.
- The button is disabled, with the reason, when the page would not open.
