# McuShop Google Sign-In for Bagisto 2.5 – Installation Guide

**[Buy McuShop Google Sign-In – $15](https://1164974116393.gumroad.com/l/ucwunl)**

Google One Tap and "Continue with Google" for your Bagisto store.

- Version: 1.0.2
- Bagisto: 2.5.x. It uses `laravel/socialite` and `firebase/php-jwt`, which come with Bagisto.
- Languages included: all 23 Bagisto languages for everything customers see (English, Arabic, Bengali, Catalan, Chinese, Dutch, French, German, Hebrew, Hindi, Indonesian, Italian, Japanese, Persian, Polish, Portuguese, Romanian, Russian, Sinhala, Spanish, Swahili, Turkish, Ukrainian). Texts Bagisto already has use Bagisto's own translation. Admin screens are in English (and Turkish).
- Requirements: Bagisto 2.5.x on PHP 8.4 or newer, with the database your Bagisto install already uses. No extra composer package.
- Any currency and country: prices, dates and numbers follow your store's own currency and locale settings.

## What it does

- One Tap: a "Continue as …" card in the corner of the page; customers sign in or sign up with one tap, no password. You choose the pages where it appears.
- Automatic sign-in for returning Google customers (not after they sign out).
- A Google button on the sign-in and sign-up pages and in the checkout sign-in window: Google's own button (pop-up, Client ID only) or a button in your store colours (redirect, needs the Client Secret).
- New customers are created from the name and e-mail Google has verified; their e-mail counts as verified. Customer group, landing page and profile photo are configurable.
- Account matching: if the verified Google e-mail belongs to an existing customer, the Google account is linked to it. Customers can link and unlink Google under My Account > Profile.
- Security: Google signature, Client ID, expiry and a single-use nonce bound to the session are checked on the server; disabled accounts cannot sign in; rate limited.
- Admin > McuShop > Google Sign-In: 30-day summary and a log of sign-ins, sign-ups, matches and failures with reasons.

## 1. Upload the files

Take a backup, then unzip the package into the root folder of your Bagisto install. It adds `packages/McuShop/GoogleLogin` and `packages/McuShop/Core` (the shared McuShop admin menu; if another McuShop package already added it, overwrite it).

## 2. Register the package

In `composer.json`, inside `autoload > psr-4`, add:

```json
"McuShop\\GoogleLogin\\": "packages/McuShop/GoogleLogin/src",
```

In `bootstrap/providers.php`, add at the end of the `return [ ... ];` array:

```php
McuShop\GoogleLogin\Providers\GoogleLoginServiceProvider::class,
```

## 3. Run the commands

```bash
composer dump-autoload
php artisan migrate
php artisan optimize:clear
```

The add-on is switched off after installation; nothing changes in the store until you enable it.

## Getting a Google Client ID (about 5 minutes)

1. Open [console.cloud.google.com](https://console.cloud.google.com) and select or create a project.
2. APIs & Services > OAuth consent screen: External; app name = your store name, support e-mail, logo (optional). Scopes: email, profile, openid (default). Set the publishing status to "In production".
3. Credentials > Create credentials > OAuth client ID > Application type "Web application".
   - Authorized JavaScript origins: your store address, e.g. `https://yourstore.com` (no trailing slash; add the www address too if you use it).
   - Authorized redirect URIs: only if you use the store-colour button: `https://yourstore.com/google-login/callback`.
   The exact addresses are shown, with a Copy button, under Admin > McuShop > Google Sign-In.
4. Copy the Client ID (and the Client Secret if needed).

## Settings

Admin > Configure > McuShop > Google sign-in:

1. General: paste the Client ID and turn on Google sign-in. If left empty, the Google Client ID under Customers > Settings > Social login is used.
2. One Tap: pages, automatic sign-in, card title, delay, Safari/iPhone support.
3. Google button: sign-in / sign-up / checkout window, above or below the form, Google's button or the store-colour button, text, corners, colour, sign-up note and agreement links.
4. Sign-up and account matching: automatic sign-up, matching by e-mail, customer group, landing page for new customers, profile photo, stay signed in, linking under My Account, log retention.

## Notes

- The site must use HTTPS (except localhost); Google does not run One Tap or the button on http addresses.
- Visitors who close One Tap do not see it again for a while; this is Google's rule.
- Customers who first arrive through Google get no password; they can set one with "Forgot password". Customers without a password cannot unlink Google (so they cannot lock themselves out).
- While the add-on is on, the small Google icon in Bagisto's social login area is hidden; other networks stay as they are.
- After updating a live store: `php artisan optimize:clear`, then `php artisan optimize`.

## Updating

1. Take a backup of the files and the database.
2. Unzip the new package into the root folder of your Bagisto install and let it overwrite `packages/McuShop/GoogleLogin` and `packages/McuShop/Core`. Your settings and data are kept; they live in the database.
3. Run:

```bash
composer dump-autoload
php artisan migrate
php artisan optimize:clear
```

What changed in each version is listed in `CHANGELOG.md`.

## Removing

Delete the lines added in step 2, then run `composer dump-autoload` and `php artisan optimize:clear`.

To delete the add-on's own table as well (this removes its data):

```bash
php artisan migrate:reset --path=packages/McuShop/GoogleLogin/src/Database/Migrations
```

## License

One license = one store on one domain (plus its test copies). See `LICENSE.txt`.

[← All McuShop guides](../)
