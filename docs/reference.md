# Leaseweb integration reference

Package version 1.0.0. Part of [MyBill](https://mybill.com.bd).

## Module contract

- Kind: infrastructure provider
- Slug: `leaseweb`
- Class: `Modules\Providers\Leaseweb\LeasewebProvider`
- Installed path: `modules/providers/leaseweb/LeasewebProvider.php`

## Settings

- `api_key` (password), required — API Key. Customer Portal → API keys. Sent as the X-LSW-Auth header. Stored encrypted.
- `region` (text) — Public Cloud Region. Optional, for example eu-west-3. Limits Public Cloud and VPS servers to one region. Dedicated servers are always listed.

## Installing

Install this integration from **Admin → App Store** in MyBill. The App Store verifies the package signature and checksum, extracts it, runs a smoke test and rolls back automatically if anything fails.
