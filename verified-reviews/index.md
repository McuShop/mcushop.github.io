# McuShop Verified Buyer Reviews for Bagisto 2.5 – Installation Guide

**[Buy McuShop Verified Buyer Reviews – $12](https://1164974116393.gumroad.com/l/ofwvud)**

Only customers who bought and received a product can review it, and their reviews carry a "Verified purchase" badge.

- Version: 1.0.4
- Bagisto: 2.5.x
- Languages included: all 23 Bagisto languages for everything customers see (English, Arabic, Bengali, Catalan, Chinese, Dutch, French, German, Hebrew, Hindi, Indonesian, Italian, Japanese, Persian, Polish, Portuguese, Romanian, Russian, Sinhala, Spanish, Swahili, Turkish, Ukrainian). Texts Bagisto already has use Bagisto's own translation. Admin screens are in English (and Turkish).
- Requirements: Bagisto 2.5.x on PHP 8.4 or newer, with the database your Bagisto install already uses. No extra composer package.
- Any currency and country: prices, dates and numbers follow your store's own currency and locale settings.
- Works with the McuShop theme (all five sector designs, light and dark) and with Bagisto's default theme.

## What it does

- Only customers who bought and received the product can write a review (can be switched off).
- You choose which orders count as received: Completed, Shipped, Processing, or "Delivered by the carrier" when a shipping add-on records deliveries.
- A "Verified purchase" badge on reviews, older reviews included; it disappears if the order is cancelled.
- One review per customer per product.
- Optionally, reviews from verified buyers are published without waiting for approval.
- Customers who cannot review see why: "Only buyers can review", "Your order is on its way", "Your review was received". Guests get a "Sign in" link that brings them back.
- The rule is enforced on the server as well; Bagisto's review API is extended, no core or theme file is changed.
- Guest orders placed with the same e-mail address count once the customer registers; configurable and grouped products are supported.

## 1. Upload the files

Take a backup, then unzip the package into the root folder of your Bagisto install. It adds `packages/McuShop/VerifiedReviews` and `packages/McuShop/Core` (the shared McuShop admin menu; if another McuShop package already added it, overwrite it).

## 2. Register the package

In `composer.json`, inside `autoload > psr-4`, add:

```json
"McuShop\\VerifiedReviews\\": "packages/McuShop/VerifiedReviews/src",
```

In `bootstrap/providers.php`, add at the end of the `return [ ... ];` array:

```php
McuShop\VerifiedReviews\Providers\VerifiedReviewsServiceProvider::class,
```

## 3. Run the commands

```bash
composer dump-autoload
php artisan optimize:clear
```

There is no database table, so no migration is needed.

## Settings

Admin > Configure > Catalog > Products > Verified buyer reviews:

- Only customers who bought and received the product can review (default: on)
- Orders that count as received (default: Delivered by the carrier + Completed)
- Show the "Verified purchase" badge (default: on)
- One review per customer per product (default: on)
- Publish verified buyers' reviews without approval (default: off)

Bagisto's own settings on the same screen ("Allow customer review", "Allow guest review") keep working. Reviews are approved in Bagisto's usual screen under Admin > Customers.

## Updating

1. Take a backup of the files and the database.
2. Unzip the new package into the root folder of your Bagisto install and let it overwrite `packages/McuShop/VerifiedReviews` and `packages/McuShop/Core`. Your settings and data are kept; they live in the database.
3. Run:

```bash
composer dump-autoload
php artisan optimize:clear
```

What changed in each version is listed in `CHANGELOG.md`.

## Removing

Delete the lines added in step 2, then run `composer dump-autoload` and `php artisan optimize:clear`. No data is deleted.

## License

One license = one store on one domain (plus its test copies). See `LICENSE.txt`.

[← All McuShop guides](../)
