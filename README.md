# Infrangible Customer Group Price Preview Hyvä

Shows the prices of other customer groups on the product page of stores with a Hyvä theme, like
`infrangible/m2-customer-group-price-preview` does with Luma.

## How it works

- The price preview appears with the price and the cart button. Without this module, it is shown outside of the product
  details.
- The styles are plain CSS for Tailwind CSS 3 (Hyvä 1.3) and 4 (Hyvä 1.4 and newer).

## Configuration

The module has no settings of its own, it uses the ones of `infrangible/m2-customer-group-price-preview`.

## Requirements

- Magento Open Source or Adobe Commerce 2.4.6 or newer
- PHP 8.1 or newer
- Hyvä Theme 1.3.11 or newer
- `infrangible/m2-customer-group-price-preview` 1.1

## Installation

```bash
composer require infrangible/m2-customer-group-price-preview-hyva
bin/magento module:enable Infrangible_CustomerGroupPricePreviewHyva
bin/magento setup:upgrade
```

In production mode, also run `bin/magento setup:di:compile` and `bin/magento setup:static-content:deploy`.

Generate the styles of the Hyvä theme again afterwards (`bin/magento hyva:config:generate`, then `npm run build` in the
folder `web/tailwind` of the theme).

## License

Infrangible Customer Group Price Preview Hyvä is licensed under the MIT License - see the LICENSE file for details.
