# Seedance 2.5 API Pricing Tracker

This repository tracks public API pricing availability for ByteDance’s **Seedance 2.5** video generation model.

This tracker separates model-vendor pricing from public third-party provider rates. A provider-published Seedance 2.5 rate is now recorded. The Seedance 2.0 table is retained as a historical planning reference.

Live tracker: [Seedance 2.5 API Pricing Tracker](https://videoapicost.com/seedance-2-5-pricing)

---

## Current Status

| Item                              | Status                                    |
| --------------------------------- | ----------------------------------------- |
| Official Seedance 2.5 API pricing | No current check in this update           |
| Third-party provider pricing      | Published for Giky API                    |
| Cost calculator                   | Live calculator update pending            |
| Temporary baseline                | Seedance 2.0 pricing                      |
| Tracking status                   | Actively monitoring                       |

---

## What This Tracker Monitors

We monitor whether major API platforms and providers publish Seedance 2.5 availability or pricing information.

| Provider              | Seedance 2.5 status | Pricing status |
| --------------------- | ------------------- | -------------- |
| BytePlus / Volcengine | Monitoring          | Not published  |
| OpenRouter            | Monitoring          | Not published  |
| fal.ai                | Monitoring          | Not published  |
| PiAPI                 | Monitoring          | Not published  |
| Kie.ai                | Monitoring          | Not published  |
| EvoLink               | Monitoring          | Not published  |
| Giky API              | Public API docs     | [USD per second by resolution](https://gikyapi.com/api/catalog) |

Provider status is updated only when public information becomes available. We do not estimate or invent Seedance 2.5 pricing before official or provider-published rates are available.

---

## Seedance 2.0 Baseline

Use the checked Seedance 2.5 rate for the listed provider and resolution. Seedance 2.0 pricing remains available as a historical reference.

This baseline should not be treated as a forecast for Seedance 2.5 pricing. Actual Seedance 2.5 costs may differ depending on provider, resolution, model tier, billing unit, and API availability.

View the live baseline table here:

[Seedance 2.0 pricing baseline](https://videoapicost.com/seedance-2-5-pricing)

---

## Why This Exists

AI video API pricing is difficult to compare because providers may use different billing methods, including:

* price per second
* price per video
* token-based billing
* credit-based billing
* resolution-based pricing
* fast / standard / quality model tiers
* provider-dependent starting prices

This project is designed to help developers and AI builders track pricing status before committing to a provider or estimating production costs.

---

## Methodology

This tracker follows a conservative update policy:

1. We only record pricing that appears on public provider pages or official documentation.
2. We mark unpublished pricing as `Not published`.
3. We separate confirmed pricing from temporary baseline estimates.
4. We keep provider status and pricing status separate.
5. We link to the live tracker for the latest table and source notes.

If pricing is unclear, provider-dependent, or only shown as a starting price, it should be marked clearly rather than treated as a fixed rate.

---

## Live Tracker

The live page includes:

* Seedance 2.5 pricing status
* provider availability watchlist
* Seedance 2.0 baseline cost table
* source links
* last checked information
* pricing update notification option

Live page:

https://videoapicost.com/seedance-2-5-pricing

---

## Contribute

If you find a public Seedance 2.5 provider listing, official pricing page, or API documentation page that is not yet reflected in the tracker, please open an issue or submit a pull request.

Useful contribution details include:

* provider name
* public pricing URL
* model ID if available
* billing unit
* resolution or tier
* whether the price is fixed, estimated, or provider-dependent
* date checked

Please do not submit unverified pricing claims.

---

## Disclaimer

This repository is an independent pricing tracker and is not affiliated with ByteDance, Volcengine, BytePlus, or any third-party API provider.

Pricing can change at any time. Always verify current pricing and API availability on the provider’s official page before making production decisions.
