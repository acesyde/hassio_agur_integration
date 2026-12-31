# EAU par Agur

[![GitHub Release][releases-shield]][releases]
[![GitHub Activity][commits-shield]][commits]
[![License][license-shield]](LICENSE)

[![marketplace][marketplacebadge]][marketplace]
![Project Maintenance][maintenance-shield]

> [!WARNING]
> **This integration no longer works and is not maintained for the time being. Installing it or continuing to use it is not recommended.**
>
> The EAU par Agur portal now enforces two-factor authentication (2FA): a code sent by email must be entered at every sign-in. The session opened with that code expires after 2 hours, even while in use, and I have not found an official way to renew it without a new code.
>
> A new code would therefore be needed every 2 hours, which is incompatible with automatic updates in Home Assistant.
>
> This was observed on EAU par Agur. The Grand Paris Sud and Eau de Paris portals contain the same feature, but whether it is enabled there has not been checked.
>
> If you already use the integration, disable or remove it: its sign-in attempts may trigger emails containing codes.

_The following providers are supported :_

- [EAU par Agur][eau_agur]
- [EAU par Grand Paris Sud][eau_grandparissud]
- [EAU de Paris][eau_de_paris]

🌏
[**Français**](README.md) |
English

## Sensors

| Sensor key | Reported data | Unit |
|------------|---------------|------|
| `total_liters` | Latest meter index reported by the portal | L |
| `last_invoice` | Latest payment amount reported by the portal | € |
| `balance` | Contract account balance | € |
| `last_issued_invoice` | Latest issued invoice amount | € |

The `total_liters` sensor exposes a `reading_date` attribute when the actual reading date is provided and valid. This date may be earlier than the integration's latest refresh.

The existing `last_invoice` sensor is now named “Last payment”: it retains its payment value, entity ID and history. The new “Last issued invoice” sensor requests invoices sorted by descending issue date and checks the returned order. Normally only the first page is needed; further pages are read only if the latest issue date spans several pages. A monthly direct debit can therefore differ from the invoice amount.

The “Last issued invoice” sensor also exposes `issue_date`: its issue timestamp in ISO format with timezone. The attribute is removed when no invoice is available or its lookup fails, with no additional API request.

The new sensor preserves zero invoices and negative credit notes. With no invoice or a failed read, it stays unknown rather than substituting the payment amount. It does not represent cumulative spending. Customized names and existing entity IDs are not automatically renamed; the new invoice history starts when installed.

The balance retains the portal's sign, including zero and negative amounts. It is not the cumulative cost of water. A balance-reading error leaves the other data available; authentication errors are still handled at account level.

### Multiple contracts

Each contract has its own integration entry and device. After signing in, choose the contract to add; a single contract is selected automatically. To add another contract from the same account, add the integration again and select it. The same contract cannot be added twice for the same provider.

Existing installations retain their contract, identifiers, customized names and history, without removal or reconfiguration. New devices include the provider name and contract number. Each entry keeps an independent session and refresh cycle; password changes must be applied to each entry for the account. Contracts show their status when provided by the portal, including terminated contracts.

### Entity IDs

The keys above are not full entity IDs. For **new entities**, Home Assistant generates `sensor.…` IDs using the format selected in its settings: area, parent device, device and entity. Parts without a value are omitted; names depend on the available information and the selected entity-ID language.

IDs of **existing registered entities**, including customized IDs, are preserved during an update. Changing the naming format does not rename them automatically. To rename an existing entity, edit its ID in its settings and check references in your automations and dashboards.

### Updates

The integration polls the portal every **4 hours**. New readings depend on the provider's own update schedule; these are not real-time measurements.

## Installation

### Home Assistant Marketplace (2026.11+)

1. In Home Assistant, go to **Settings → Marketplace**.
2. Choose **Add from link**, paste `https://github.com/acesyde/hassio_agur_integration` and connect your GitHub account if asked.
3. Install **EAU par Agur**, then restart Home Assistant.

Or click this button:

[![Open your Home Assistant instance and open a repository inside the Home Assistant Marketplace.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=acesyde&repository=hassio_agur_integration&category=integration)

> Since 2026.11, HACS is built into Home Assistant as the Marketplace. Existing HACS installs are migrated automatically.

### Manual

1. Using the tool of choice open the directory (folder) for your HA configuration (where you find `configuration.yaml`).
2. If you do not have a `custom_components` directory (folder) there, you need to create it.
   3In the `custom_components` directory (folder) create a new folder called `eau_agur`.
3. Download _all_ the files from the `custom_components/eau_agur/` directory (folder) in this repository.
4. Place the files you downloaded in the new directory (folder) you created.
5. Restart Home Assistant
6. In the HA UI go to "Configuration" -> "Integrations" click "+" and search for "EAU par Agur"

## Configuration is done in the UI

## Contributions are welcome!

If you want to contribute to this please read the [Contribution guidelines](CONTRIBUTING.md)

***

[eau_agur]: https://www.agur.fr/

[eau_grandparissud]: https://abonne-eau.grandparissud.fr/

[eau_de_paris]: https://agence.eaudeparis.fr/

[commits-shield]: https://img.shields.io/github/commit-activity/y/acesyde/hassio_agur_integration.svg?style=for-the-badge

[commits]: https://github.com/acesyde/hassio_agur_integration/commits/main

[marketplace]: https://www.home-assistant.io/integrations/marketplace/#custom-repositories

[marketplacebadge]: https://img.shields.io/badge/Marketplace-Custom-orange.svg?style=for-the-badge

[license-shield]: https://img.shields.io/github/license/acesyde/hassio_agur_integration.svg?style=for-the-badge

[maintenance-shield]: https://img.shields.io/badge/maintainer-Pierre%20Emmanuel%20Mercier%20%40acesyde-blue.svg?style=for-the-badge

[releases-shield]: https://img.shields.io/github/release/acesyde/hassio_agur_integration.svg?style=for-the-badge

[releases]: https://github.com/acesyde/hassio_agur_integration/releases
