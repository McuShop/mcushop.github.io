# McuShop PayTR Payment for Bagisto 2.5 – Installation Guide

Accept credit and debit card payments in Bagisto 2.5 through PayTR’s hosted iFrame checkout. Customers enter their card details in PayTR’s form. Bagisto creates the order after PayTR confirms the payment.

- Version 1.1.2
- Bagisto 2.5.x on PHP 8.4 or newer
- PayTR merchant account.
- Supported currencies: TRY, USD, EUR, GBP and RUB. The product-page installment table is available for TRY.
- English and Turkish language files.
- Works with the default Bagisto theme and McuShop Theme.

## Features

- 3D Secure checkout and an optional product-page installment table.
- Configurable installment limits and settings for who pays the installment surcharge.
- Full and partial card refunds from the Bagisto admin when refunds through PayTR are enabled.

## 1. Upload the files

Back up your Bagisto installation. Unzip the outer download, then extract `McuShop-PayTR-1.1.2.zip` into the Bagisto root directory. The extension files go in `packages/McuShop/PayTR`. If `packages/McuShop/Core` is absent, extract the included Core ZIP into the same root to enable the McuShop admin menu.

## 2. Register the extension

In `composer.json`, add this entry under `autoload > psr-4`.

```json
"McuShop\\PayTR\\": "packages/McuShop/PayTR/src"
```

In `bootstrap/providers.php`, add this entry to the provider array.

```php
McuShop\PayTR\Providers\PayTRServiceProvider::class,
```

## 3. Refresh Bagisto

Run these commands from the Bagisto root directory.

```bash
composer dump-autoload
php artisan optimize:clear
```

This version requires no database migration.

## 4. Configure the payment method

In the Bagisto admin, go to **Configure → Sales → Payment Methods → PayTR (McuShop)**.

1. Enter the merchant ID, merchant key and merchant salt from your PayTR merchant panel. Enable the payment method and save.
2. Copy the **Notification URL** from the Bagisto settings page into **Destek & Kurulum → Ayarlar → Bildirim URL** in the PayTR merchant panel. PayTR uses this URL to notify Bagisto when a payment is confirmed.
3. Enable **Test mode** and verify that a test payment creates a single order. Disable test mode when you are ready to accept live payments.

## Updating

Back up your installation and replace the extension files with the new version. Run `composer dump-autoload` and `php artisan optimize:clear`. See the packaged changelog for version-specific steps.

## Removing

Remove the autoload and provider entries added in step 2 and remove the `packages/McuShop/PayTR` directory. Run `composer dump-autoload` and `php artisan optimize:clear`. Existing Bagisto orders are retained.

## License

See `LISANS.txt` in the extension package.

[← All McuShop guides](../)
