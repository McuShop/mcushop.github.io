# McuShop Product Questions & Answers for Bagisto 2.5 – Installation Guide

**[Buy McuShop Product Questions & Answers – $12](https://1164974116393.gumroad.com/l/rkpmw)**

Customers ask questions on the product page, you answer them in the admin panel, and approved questions are published with their answers.

- Version: 1.0.8
- Bagisto: 2.5.x
- Languages included: all 23 Bagisto languages for everything customers see (English, Arabic, Bengali, Catalan, Chinese, Dutch, French, German, Hebrew, Hindi, Indonesian, Italian, Japanese, Persian, Polish, Portuguese, Romanian, Russian, Sinhala, Spanish, Swahili, Turkish, Ukrainian). Texts Bagisto already has use Bagisto's own translation. Admin screens are in English (and Turkish).
- Requirements: Bagisto 2.5.x on PHP 8.4 or newer, with the database your Bagisto install already uses. No extra composer package.
- Any currency and country: prices, dates and numbers follow your store's own currency and locale settings.
- Works with the McuShop theme and with Bagisto's default theme; no theme change needed.

## What it does

- A Questions & Answers section on the product page (one card on phones, two on tablets, three on desktop; answered questions first). It loads when it scrolls into view, so it does not slow the page down.
- Customers must be signed in to ask; their name and e-mail come from the account. Guests get a "Sign in" button and return to the same product. Optional "e-mail me when answered".
- Privacy: e-mail addresses are never shown. Unless the customer chooses to show their full name, it is masked ("Ay*** Ka***").
- Questions stay hidden until you approve them (can be switched off).
- Admin > Catalog > Product Questions: search and filter, answer one by one, bulk approve, reject and delete, Bagisto role permissions (view, answer, delete).
- E-mails: to the admin for a new question, to the customer when it is answered. Questions are saved even if mail sending fails.
- Spam protection: rate limit (5 questions per 10 minutes per visitor), hidden bot field, HTML stripping.

## 1. Upload the files

Take a backup, then unzip the package into the root folder of your Bagisto install. It adds `packages/McuShop/Questions` and `packages/McuShop/Core` (the shared McuShop admin menu; if another McuShop package already added it, overwrite it).

## 2. Register the package

In `composer.json`, inside `autoload > psr-4`, add:

```json
"McuShop\\Questions\\": "packages/McuShop/Questions/src",
```

In `bootstrap/providers.php`, add at the end of the `return [ ... ];` array:

```php
McuShop\Questions\Providers\QuestionsServiceProvider::class,
```

## 3. Run the commands

```bash
composer dump-autoload
php artisan migrate
php artisan optimize:clear
```

## Using it

- Answering: Admin > Catalog > Product Questions. Open a question, write the answer and choose "Answer and publish" (or "Reject"). Permissions: Settings > Roles > Catalog > Product Questions.
- Settings: Admin > Configure > Catalog > Products > Questions & Answers – turn the section on or off per channel, publish without approval, e-mail notifications, number of questions shown at once.
- E-mails use Bagisto's mail settings (Configure > General > Email). If sending fails, the question and answer are still saved and the error is written to `storage/logs`.

## Updating

1. Take a backup of the files and the database.
2. Unzip the new package into the root folder of your Bagisto install and let it overwrite `packages/McuShop/Questions` and `packages/McuShop/Core`. Your settings and data are kept; they live in the database.
3. Run:

```bash
composer dump-autoload
php artisan migrate
php artisan optimize:clear
```

What changed in each version is listed in `CHANGELOG.md`.

## Removing

Delete the lines added in step 2. To drop the questions table as well:

```bash
php artisan migrate:reset --path=packages/McuShop/Questions/src/Database/Migrations
```

## License

One license = one store on one domain (plus its test copies). See `LICENSE.txt`.

[← All McuShop guides](../)
