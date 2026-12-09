# Leaseweb for MyBill

Leaseweb dedicated servers, Public Cloud instances and VPS through the Leaseweb API: list, power, reinstall, console, IPs and reverse DNS.

This is the official Leaseweb infrastructure provider for [MyBill](https://mybill.com.bd), the self-hosted billing and hosting-automation platform. Install it from **Admin → App Store** inside MyBill; you do not need to download anything by hand.

- Leaseweb website: https://www.leaseweb.com

## Server types

Leaseweb supports VPS and dedicated servers through MyBill.

## Installing

1. In MyBill, open **Admin → App Store**.
2. Find **Leaseweb** and press **Install**.
3. Enter your admin password to confirm.
4. Configure it under the matching Setup page and enter the Leaseweb credentials below.

## Configuration

### Settings this integration needs

| Setting | Type | Required |
| --- | --- | --- |
| API Key | password | Yes |
| Public Cloud Region | text | No |

- **API Key** — Customer Portal → API keys. Sent as the X-LSW-Auth header. Stored encrypted.
- **Public Cloud Region** — Optional, for example eu-west-3. Limits Public Cloud and VPS servers to one region. Dedicated servers are always listed.

## Requirements

- MyBill 1.0.50 or newer
- A licensed MyBill installation

## Version

Current release: **1.0.0**. See [CHANGELOG.md](CHANGELOG.md) and the [Releases](https://github.com/mybill-self/mybill-leaseweb/releases) page.

## Support

This package is maintained by the MyBill team. For help, see https://mybill.com.bd or contact MyBill support.

## Licence

Proprietary. The published package is distributed in encoded form and requires a valid MyBill licence to run. All rights reserved.
