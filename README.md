# Kkkonrad_Brands

Brand (manufacturer) pages for Magento 2: a logo strip on the home page, an
A–Z brand index at `/producenci` and a product listing per brand at
`/producenci/<slug>`. Works with Hyvä and Luma. No tables of its own: a brand
is an option of core's `manufacturer` attribute and its logo is the option's
swatch image.

![Brand index at /producenci](docs/images/brands-index.png)

## Features

- **Brand index** `/producenci`: logo cards sorted A–Z (a brand without a logo shows its initial)
- **Brand page** `/producenci/<slug>`: logo, "All brands" link and the theme's own product list,
  toolbar and cards, limited to visible, in-stock products of that brand
- **Home page strip**: "Our brands" logo row
- **Slugs** generated from the label (`Tundra Co.` → `tundra-co`); an unknown slug returns 404
- Saving the attribute purges the cached pages that list brands

![Brand page](docs/images/brand-page.png)

![Logo strip on the home page](docs/images/brands-strip.png)

## Requirements

- Magento 2.4, PHP 8.1+ (`Magento_Catalog`, `Magento_Swatches`)
- Hyvä or Luma

## Installation

```bash
git clone https://github.com/kkraszy/magento-2-brands.git app/code/Kkkonrad/Brands
bin/magento module:enable Kkkonrad_Brands
bin/magento setup:upgrade
bin/magento cache:flush
```

`setup:upgrade` runs a data patch that turns `manufacturer` into a **visual swatch**
attribute and adds it to every attribute set.

## How to use

1. **Stores → Attributes → Product → `manufacturer`** → *Manage Swatch* → **Add Swatch**.
   Type the brand name and upload its logo as the swatch image (the original upload is
   used, not the 30×20 thumbnail). Save the attribute.
2. Assign the brand to products: **Catalog → Products → edit → Manufacturer**, or select
   many products and use **Actions → Update attributes**.
3. Open `/producenci` — the brand appears with its logo; click it to see its products.
4. Link `/producenci` from your menu or footer.

## How it works

- `Controller\Router` resolves `/producenci/<slug>` before the standard router.
- The brand page reuses the block tree of core's advanced search result over a
  collection filtered by `manufacturer`, so it renders with the theme's own toolbar and
  product cards.

## Not included

- Layered navigation on brand pages.
- Brand descriptions, banners and meta fields (an attribute option has none).
