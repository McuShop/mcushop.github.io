# McuShop iyzico Payment for Bagisto 2.5 – Installation Guide

Accept credit and debit card payments in Bagisto 2.5 through iyzico Checkout Form. Merchants can show the hosted form on the checkout page, in a pop-up, or on an iyzico-hosted page.

- Version 1.1.2
- Bagisto 2.5.x on PHP 8.4 or newer
- iyzico merchant account, or an iyzico sandbox account for testing.
- Supported currencies: TRY, USD, EUR, GBP, CHF, NOK and RUB.
- English and Turkish language files.
- Works with the default Bagisto theme and McuShop Theme.

## Screenshots

- [iyzico at checkout](../assets/iyzico/checkout-preview.png), shown with a sample cart.
- [iyzico settings in Bagisto](../assets/iyzico/sandbox-settings.png), with Sandbox mode enabled.

## Features

- 3D Secure checkout with server-side payment confirmation before the order is created.
- Configurable installment limits and an optional product-page installment table.
- Full and partial card refunds from the Bagisto admin when refunds through iyzico are enabled.

## 1. Upload the files

Back up your Bagisto installation. Unzip the outer download, then extract `McuShop-Iyzico-1.1.2.zip` into the Bagisto root directory. The extension files go in `packages/McuShop/Iyzico`. If `packages/McuShop/Core` is absent, extract the included Core ZIP into the same root to enable the McuShop admin menu.

## 2. Register the extension

In `composer.json`, add this entry under `autoload > psr-4`.

```json
"McuShop\\Iyzico\\": "packages/McuShop/Iyzico/src"
```

In `bootstrap/providers.php`, add this entry to the provider array.

```php
McuShop\Iyzico\Providers\IyzicoServiceProvider::class,
```

## 3. Refresh Bagisto

Run these commands from the Bagisto root directory.

```bash
composer dump-autoload
php artisan optimize:clear
```

This version requires no database migration.

## 4. Configure the payment method

In the Bagisto admin, go to **Configure → Sales → Payment Methods → iyzico (McuShop)**.

1. Enable **Sandbox** and enter the API key and secret key from your iyzico sandbox account. Enable the payment method and save.
2. Choose how the checkout form should open. Copy the **Notification address** from Bagisto into **Ayarlar → Firma Ayarları → Bildirimler** in the iyzico merchant panel.
3. Verify that a sandbox payment creates a single order. When you are ready to accept live payments, enter your live credentials, configure the notification URL in the live merchant panel and disable **Sandbox**.

## Updating

Back up your installation and replace the extension files with the new version. Run `composer dump-autoload` and `php artisan optimize:clear`. See the packaged changelog for version-specific steps.

## Removing

Remove the autoload and provider entries added in step 2 and remove the `packages/McuShop/Iyzico` directory. Run `composer dump-autoload` and `php artisan optimize:clear`. Existing Bagisto orders are retained.

## License

See `LISANS.txt` in the extension package.

[← All McuShop guides](../)
