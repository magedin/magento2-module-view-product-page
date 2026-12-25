# View Product Page for Magento 2

![Magento 2 Coding Standard](https://github.com/magedin/magento2-module-view-product-page/workflows/Magento%202%20Coding%20Standard/badge.svg)

## Description

Adds a **View on Storefront** button to the product edit page of the Magento admin. It opens the page that
customers see, in the store view selected in the form.

## Features

- Opens the product on the storefront in a new tab, from the product edit page.
- Follows the store view selected in the form. For "All Store Views", it opens the default store view when the
  product is sold there, or else a store view of a website where it is sold.
- Works with one address per store view, store codes in the address, or several store views at the same address.
- When the page would not open, the button is disabled and its tooltip tells the reason: product disabled, not
  visible individually, not assigned to the website, or store view disabled.
- Not shown while a product was not saved yet.
- English and Portuguese (Brazil).

## Requirements

- Magento Open Source or Adobe Commerce 2.3.7 or later
- PHP 7.4 or later

The storefront theme makes no difference: the extension changes only the admin.

## Installation

```bash
composer require magedin/module-view-product-page
bin/magento module:enable MagedIn_ViewProductPage
bin/magento setup:upgrade
bin/magento setup:di:compile
```

In production mode, also run `bin/magento setup:static-content:deploy`.

## Manual Installation

Copy the files to `app/code/MagedIn/ViewProductPage` and run the three `bin/magento` commands above.

## Configuration

There is nothing to configure.

## Usage

1. Open **Catalog > Products** and edit a product.
2. Select a store view in **Scope**, if you want a specific one.
3. Click **View on Storefront**.

The page shows the product as it was last saved. Save your changes before opening it.

## Technical Implementation

| Class | Role |
|---|---|
| `Block\Adminhtml\Catalog\Product\Edit\ViewProduct` | Button added to the `product_form` UI component |
| `Model\StoreResolver` | Chooses the store view to open |
| `Model\ProductPageAvailability` | Tells why the page cannot be opened |
| `Model\StorefrontUrl` | Builds the address |

The product of the edit form is never changed. Magento uses the store of that instance to decide where the form is
saved, so `StorefrontUrl` works on a copy.

Unit tests are in `Test/Unit`:

```bash
vendor/bin/phpunit -c dev/tests/unit/phpunit.xml.dist app/code/MagedIn/ViewProductPage/Test/Unit
```

## Customization

Use a plugin on `ProductPageAvailability::getUnavailableReason()` to add your own reasons, or on
`StoreResolver::resolve()` to choose another store view. To change only the address, use
`ViewProduct::getProductUrl()`.

## Troubleshooting

- **The button is disabled.** Hold the pointer over it to read the reason.
- **The next page opens in another store view.** When store views share the same address, the button chooses the
  store view of the product page only. Use the store switcher of the storefront to continue in it.
- **The page is not up to date.** Clean the page cache and check that the indexers ran.
- **A product changed in "All Store Views" does not change on the storefront.** Up to version 1.0.1, a product
  saved in "All Store Views" was saved in the default store view. The values saved there still have priority. Select
  the default store view in **Scope** and check **Use Default Value** in the fields that should follow
  "All Store Views".

## Support

Write to support@magedin.com.

## License

Free and open source, under the [Open Software License 3.0](LICENSE.txt).

## Changelog

See [CHANGELOG.md](CHANGELOG.md).
