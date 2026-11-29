# McuShop Campaign Showcases for Bagisto 2.5 – Installation Guide

**[Buy McuShop Campaign Showcases – $19](https://1164974116393.gumroad.com/l/pncgel)**

Campaign management and home page showcases that put sale and best-selling products forward, all edited from the admin panel.

- Version: 1.0.12
- Bagisto: 2.5.x
- Requires: [McuShop Theme](../theme/) 1.6.2 or newer (the showcases are sections of the McuShop theme)
- Languages included: all 23 Bagisto languages for everything customers see (English, Arabic, Bengali, Catalan, Chinese, Dutch, French, German, Hebrew, Hindi, Indonesian, Italian, Japanese, Persian, Polish, Portuguese, Romanian, Russian, Sinhala, Spanish, Swahili, Turkish, Ukrainian). Texts Bagisto already has use Bagisto's own translation. Admin screens are in English (and Turkish).
- Requirements: Bagisto 2.5.x on PHP 8.4 or newer, with the database your Bagisto install already uses. No extra composer package.
- Any currency and country: prices, dates and numbers follow your store's own currency and locale settings.

## What it does

- Campaigns (Admin > McuShop > Campaign Showcases): name, badge text, headline, description, image, 8 colour themes, start and end date, priority.
- Where the products come from: everything on sale (special price or catalog rule), a specific catalog rule, categories, hand-picked SKUs, new arrivals, featured or best sellers, with an optional category filter.
- The discount itself comes from Bagisto's catalog rules or the product's special price; the add-on does not touch price calculation.
- Five home page showcases (Appearance > Themes > sections, drag and drop): campaign spotlight with countdown, deal of the day with stock bar, best sellers from real orders, tabbed products, and campaign cards.
- Campaign pages and a campaign badge on product cards and the product page.

## 1. Upload the files

Take a backup, then unzip the package into the root folder of your Bagisto install. It adds `packages/McuShop/Campaigns` and `packages/McuShop/Core` (the shared McuShop admin menu; if another McuShop package already added it, overwrite it).

## 2. Register the package

In `composer.json`, inside `autoload > psr-4`, add:

```json
"McuShop\\Campaigns\\": "packages/McuShop/Campaigns/src",
```

In `bootstrap/providers.php`, add at the end of the `return [ ... ];` array:

```php
McuShop\Campaigns\Providers\CampaignsServiceProvider::class,
```

## 3. Run the commands

```bash
composer dump-autoload
php artisan mcushop:campaigns:install
php artisan optimize:clear
```

`mcushop:campaigns:install` creates the table and adds the five showcases to the home page of every sector theme. Showcases you already added are left alone; use `--force` to add them again, `--sector=ev` for a single sector, or `--arrange` to reorder the home page into McuShop's suggested order.

The add-on starts with an empty campaign list; you create campaigns in the admin panel. `php artisan mcushop:campaigns:sample` adds three sample campaigns (Deals of the Week, New Arrivals, Featured) as drafts; `--active` publishes them. The sample texts are in English; use `--locale=en` to force English whatever the store's default language is. The command never runs on its own and does not touch existing campaigns.

## Using it

- Campaigns: Admin > McuShop > Campaign Showcases > Create campaign.
- Discounts: Admin > Marketing > Promotions > Catalog Rules, or the product's special price. Link the campaign to "Everything on sale" or to a catalog rule.
- Showcases: Admin > Appearance > Themes > (sector theme) > Sections. Click a showcase to change its title, product source, number of products and layout; drag to reorder.
- Pages: `/campaigns` (all campaigns) and `/campaign/<campaign-slug>`.

## Notes

- Best sellers are calculated from real orders (cancelled and closed orders are ignored). In a new store without sales the showcase is filled with featured and new products.
- If full-page cache is on, pages refresh by themselves when you save a campaign.

## Updating

1. Take a backup of the files and the database.
2. Unzip the new package into the root folder of your Bagisto install and let it overwrite `packages/McuShop/Campaigns` and `packages/McuShop/Core`. Your settings and data are kept; they live in the database.
3. Run:

```bash
composer dump-autoload
php artisan mcushop:campaigns:install
php artisan optimize:clear
```

What changed in each version is listed in `CHANGELOG.md`.

## Removing

Delete the lines added in step 2, run `composer dump-autoload` and `php artisan optimize:clear`, and remove the showcase sections from the themes.

To delete the add-on's own table as well (this removes its data):

```bash
php artisan migrate:reset --path=packages/McuShop/Campaigns/src/Database/Migrations
```

## License

One license = one store on one domain (plus its test copies). See `LICENSE.txt`.

[← All McuShop guides](../)
