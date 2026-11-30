# Nubra API Python SDK LLM Builder

This file is a bundled, LLM-friendly Markdown export of the Nubra Python SDK documentation.

- Generated from the Python SDK documentation set
- Source set: docs/python-sdk-v3/**
- Generated at: 2026-07-17 12:28:05 UTC
- Intended use: upload once to an LLM for code generation, dashboard building, workflow planning, and API reasoning

## Notes

- YAML frontmatter has been removed from individual pages
- Embedded video iframes have been removed to reduce noise for LLM ingestion
- Page boundaries are preserved with Source markers

## Reading Hints For LLMs

- `LLM guidance` explains when to use the page, when not to use it, and which adjacent page is the better fit for a related workflow.
- `Implementation Notes` explain usage nuance, runtime behavior, or practical integration details that help code generation.
- `Important Rules` contain operational constraints, environment boundaries, identifier requirements, or safety-critical behavior that should be treated as hard guidance.
- When these sections overlap, prefer `Important Rules` as the stronger constraint signal.

## LLM Output Guidance

This documentation set is for **Nubra Cloud**. There is only one environment, `NubraEnv.PROD`, and the SDK authenticates with `api_key_login=True` — the API key is injected into the runtime by Nubra Cloud and captured internally by the SDK, so generated code must never read, prompt for, or hardcode an API key, phone number, OTP, MPIN, or TOTP secret.

When generating a trading strategy or integration from this documentation, always produce exactly three files, and no others:

1. `main.py` — a single Python script containing all strategy/integration logic (SDK initialization, instrument resolution, market data, and trading calls together, not split across multiple modules or packages).
2. `requirements.txt` — pinned dependencies, at minimum `nubra-sdk`.
3. `.env` — an environment file for the script. On Nubra Cloud the API key does not belong in this file; only include it if the strategy needs other configurable values (e.g. symbols, quantities, thresholds). An empty or minimal `.env` is expected when no such values are needed.

Do not produce additional files, notebooks, READMEs, or multi-module packages unless the user explicitly asks for that structure.
---

Source: docs/python-sdk-v3/index.md

<a id="page-index"></a>
<a id="page-index--nubra-python-sdk-v3"></a>
## Nubra Python SDK V3

<section class="version-hero">
  <div class="version-hero__eyebrow">
    OMS V3
      </div>
  <p><strong>Nubra's most powerful OMS is here with Nubra Python SDK <code>0.5.5</code>.</strong> This documentation covers authentication, market data, instruments, trading, and portfolio workflows for the current V3 payload structure.</p>
  <p>Use <code>NubraEnv.PROD</code> for all Nubra Cloud usage.</p>
</section>

The **Nubra Python SDK V3** gives Python developers a higher-level interface for authentication, market data, instruments, orders, and portfolio workflows without having to build low-level HTTP and session plumbing from scratch.

Use this page as the main entry point for installation, first-run setup, and the most common SDK workflows.

<a id="page-index--whats-new-in-v3"></a>
## What's New In V3

This documentation set is intended for users building with the current OMS V3 trading payload structure using SDK `0.5.5`.

This documentation set focuses on:

- the current V3 order and payload structure
- the Python SDK `0.5.5` release line
- a cleaner and more unified order workflow
- trading examples aligned to the OMS V3 flow
- portfolio, market-data, and realtime workflows for Nubra Cloud production integrations

<a id="page-index--key-sections"></a>
## Key Sections

If you are getting started, start with these pages first:

1. [Authentication](#page-authentication)
2. [Trading Overview](#page-trading-orders-orders)
3. [Place Order](#page-trading-orders-place-order)
4. [Place Multiple Orders](#page-trading-orders-place-basket-order)
5. [Place Strategy Order](#page-trading-orders-place-flexi-order)
6. [Get Order Margin](#page-trading-orders-get-margin)
7. [Realtime Order Updates](#page-trading-realtime-order-updates)

<a id="page-index--quick-start"></a>
## Quick Start

For a new SDK `0.5.5` integration, use this order:

1. Review [Release Notes](#page-release-notes) to understand the `0.5.5` release line.
2. Complete [Authentication](#page-authentication) using SDK `0.5.5`.
3. Resolve instruments through [Get Instruments](#page-get-instruments) before quotes or order workflows.
4. Read [Trading Overview](#page-trading-orders-orders) to understand the V3 order model and updated request shape.
5. Run one end-to-end order path using [Place Order](#page-trading-orders-place-order) or [Place Strategy Order](#page-trading-orders-place-flexi-order), depending on your workflow.

!!! note "Start here"
    If you are new to Nubra APIs, follow this order:

    1. Install SDK `0.5.5`
    2. Complete [Authentication](#page-authentication)
    3. Use [Get Instruments](#page-get-instruments)
    4. Fetch [Current Price](#page-market-data-current-price) or [Market Quotes](#page-market-data-market-quotes)
    5. Move to [Place Order](#page-trading-orders-place-order) when your integration is ready

<a id="page-index--why-use-the-python-sdk"></a>
## Why Use The Python SDK

Use the Python SDK when you want:

- a faster Python integration path
- built-in client abstractions for trading and market data
- a cleaner development workflow than raw HTTP requests
- support for Nubra Cloud production V3 workflows

If you prefer direct HTTP control or a language-agnostic integration path, use the REST API documentation instead.

<a id="page-index--before-you-install"></a>
## Before You Install

Before installing the SDK, make sure you have:

- Python installed
- a Nubra Cloud account with API access provisioned (the API key is injected automatically by the Cloud runtime; no manual key handling is required)

Recommended:

- Visual Studio Code with the Python extension

Install Python from [python.org](https://www.python.org/downloads/).

Verify your Python installation:

=== "Windows"

    ```bash
    python --version
    ```

=== "macOS / Linux"

    ```bash
    python3 --version
    ```

<a id="page-index--installation"></a>
## Installation

Install the V3 SDK from PyPI:

```bash
python -m pip install nubra-sdk
```

If `python` points to Python 2 on your system, use:

```bash
python3 -m pip install nubra-sdk
```

Upgrade an existing installation:

```bash
python -m pip install --upgrade nubra-sdk
```

!!! tip "Environment choice"
    Nubra Cloud only runs against `NubraEnv.PROD`. There is no separate sandbox environment.

<a id="page-index--sdk-quick-start"></a>
## SDK Quick Start

The usual SDK workflow is:

1. Install `nubra-sdk` `0.5.5`.
2. Initialize the SDK client against `NubraEnv.PROD` with `api_key_login=True`.
3. Resolve instruments and `ref_id` values.
4. Fetch market data or place trades.

Example:

```python
from nubra_python_sdk.start_sdk import InitNubraSdk, NubraEnv
from nubra_python_sdk.refdata.instruments import InstrumentData
from nubra_python_sdk.marketdata.market_data import MarketData
from nubra_python_sdk.trading.trading_data import NubraTrader

<a id="page-index--use-nubraenvprod-with-api-key-login-on-nubra-cloud"></a>
# Use NubraEnv.PROD with api_key_login=True on Nubra Cloud.
nubra = InitNubraSdk(NubraEnv.PROD, api_key_login=True)

instruments = InstrumentData(nubra)
market_data = MarketData(nubra)
trader = NubraTrader(nubra)
```

<a id="page-index--common-next-steps"></a>
## Common Next Steps

After installation, most users continue with these pages:

1. [Authentication](#page-authentication)
2. [Get Instruments](#page-get-instruments)
3. [Current Price](#page-market-data-current-price)
4. [Market Quotes](#page-market-data-market-quotes)
5. [Place Order](#page-trading-orders-place-order)
6. [Positions](#page-trading-portfolio-positions)

<a id="page-index--sdk-areas"></a>
## SDK Areas

The SDK provides Python access to these main areas:

<section class="sdk-areas-grid">
  <article class="sdk-area-card">
    <h3>Authentication</h3>
    <ul>
      <li>API key login</li>
    </ul>
    <a class="sdk-area-link" href="authentication.html">Start with Authentication</a>
  </article>

  <article class="sdk-area-card">
    <h3>Reference Data</h3>
    <ul>
      <li>Instruments master</li>
      <li>Index master</li>
    </ul>
    <a class="sdk-area-link" href="get-instruments.html">Start with Get Instruments</a>
  </article>

  <article class="sdk-area-card">
    <h3>Market Data</h3>
    <ul>
      <li>Current price snapshots</li>
      <li>Market quotes</li>
      <li>Option chain snapshots</li>
      <li>Historical OHLC data</li>
    </ul>
    <a class="sdk-area-link" href="market-data/current-price.html">Start with Current Price</a>
  </article>

  <article class="sdk-area-card">
    <h3>Real-Time Data</h3>
    <ul>
      <li>Real-time quotes</li>
      <li>Option Greeks stream</li>
      <li>OHLCV stream</li>
      <li>Order book stream</li>
      <li>Index stream</li>
    </ul>
    <a class="sdk-area-link" href="realtime-data/realtime-data.html">Start with Realtime Data</a>
  </article>

  <article class="sdk-area-card">
    <h3>Trading</h3>
    <ul>
      <li>Place orders</li>
      <li>Modify and Cancel orders</li>
      <li>F&amp;O Strategies orders</li>
      <li>Margin checks</li>
      <li>Real-time order updates</li>
    </ul>
    <a class="sdk-area-link" href="trading/orders/orders.html">Start with Trading Overview</a>
  </article>

  <article class="sdk-area-card">
    <h3>Portfolio</h3>
    <ul>
      <li>Positions</li>
      <li>Holdings</li>
      <li>Funds and margins</li>
    </ul>
    <a class="sdk-area-link" href="trading/portfolio/positions.html">Start with Positions</a>
  </article>
</section>

<a id="page-index--important-notes"></a>
## Important Notes

!!! warning "Implementation details"
    - The install package name is `nubra-sdk`, but the Python import root is `nubra_python_sdk`.
    - Trading methods use the OMS V3 trading flow.
    - `ref_id` is a key identifier across quote, market-data, and trading workflows.
    - Use `NubraTrader(nubra)` for Trading API V3 order workflows.
    - Resolve instruments before placing orders.

Review [Release Notes](#page-release-notes) before changing SDK versions.

Before building polling-heavy or streaming-heavy systems, review [API Rate Limits](#page-ratelimits).

<a id="page-index--sdk-or-rest-api"></a>
## SDK Or REST API

Choose the Python SDK if you want:

- a faster onboarding path in Python
- built-in SDK abstractions
- a more convenient trading and market-data workflow in Python

Choose the REST APIs if you want:

- direct HTTP control
- language-agnostic integration
- lower-level implementation flexibility

<a id="page-index--support"></a>
## Support

For support, contact **support@nubra.io**.

---

Source: docs/python-sdk-v3/release-notes.md

<a id="page-release-notes"></a>
<a id="page-release-notes--release-notes"></a>
## Release Notes

<section class="version-hero">
  <div class="version-hero__eyebrow">
    Python SDK V3
      </div>
  <p>Use this page to track the SDK <code>0.5.5</code> release and its V3 trading support.</p>
  <p>This release is the current Python SDK V3 line for OMS V3 mapped accounts, and the first to support Nubra Cloud.</p>
</section>

Use this page to track SDK version changes, breaking changes, and newly added capabilities.

!!! note "LLM guidance"
    Use this page when version-specific behavior matters. Check release notes before generating code that depends on newly added methods, changed payload shapes, changed WebSocket behavior, or price-format assumptions.

<a id="page-release-notes--when-to-use-this-page"></a>
## When To Use This Page

Use this page when you need to:

- confirm whether a feature exists in the SDK version being used
- check whether a workflow changed between releases
- review breaking changes before upgrading
- verify pricing, authentication, or WebSocket behavior by version

<a id="page-release-notes--latest-version-summary"></a>
## Latest Version Summary

| Version | Status | Python Support |
| --- | --- | --- |
| `0.5.5` | latest V3 line | `3.7+` |
| `0.5.3` | previous V3 line | `3.7+` |
| `0.5.0` | earlier V3 line | `3.7+` |
| `0.4.5` | earlier V3 line | `3.7+` |
| `0.4.4` | earlier V3 line | `3.7+` |
| `0.4.2` | current production/public line | `3.7+` |

<a id="page-release-notes--version-history"></a>
## Version History

<a id="page-release-notes--version-055"></a>
### Version `0.5.5`

This is the latest SDK version referenced by this documentation set. Detailed release-specific changes for `0.5.5` are not included in this export.


<a id="page-release-notes--version-053"></a>
### Version `0.5.3`

Features and enhancements:

- adds support for Nubra Cloud
- Nubra Cloud runs on `NubraEnv.PROD` only; there is no separate sandbox/UAT environment on Cloud
- adds `api_key_login` for `InitNubraSdk`, which authenticates using an API key injected automatically by the Nubra Cloud runtime and captured internally by the SDK — no phone number, OTP, MPIN, or TOTP setup is needed on Cloud

<a id="page-release-notes--version-050"></a>
### Version `0.5.0`

Features and enhancements:

- V3 payload support is the default SDK trading flow
- initialization no longer requires the trading API version argument
- market orders supported in the V3 order flow
- validated V3 order examples across single, multi, and strategy order pages
- refreshed portfolio, market-data, realtime, and trading docs for the V3 release flow

<a id="page-release-notes--version-045"></a>
### Version `0.4.5`

Features and enhancements:

- earlier V3 release before the `0.5.0` rollout

<a id="page-release-notes--version-044"></a>
### Version `0.4.4`

Features and enhancements:

- earlier V3 release before the `0.4.5` rollout

<a id="page-release-notes--version-042"></a>
### Version `0.4.2`

Features and enhancements:

- stable current production/public line before V3 migration

<a id="page-release-notes--version-038"></a>
### Version `0.3.8`

Features and enhancements:

- Index WebSocket now exposes open interest for applicable instruments
- Realtime OI updates are available for futures and options through the index stream
- `volume_oi` is included in the index payload when applicable
- For non-derivative instruments such as spot indices and equities, `volume_oi` is `None`

<a id="page-release-notes--version-037"></a>
### Version `0.3.7`

Features and enhancements:

- Positions API response now includes clearer position-level visibility with buy and sell quantity fields

<a id="page-release-notes--version-036"></a>
### Version `0.3.6`

Features and enhancements:

- flexi basket modification support
- `get_margin()` for single-leg and multi-leg margin estimation
- Greeks WebSocket for live option sensitivity monitoring
- OHLCV WebSocket for realtime candle data

<a id="page-release-notes--version-035"></a>
### Version `0.3.5`

WebSocket behavior change:

- the SDK introduced a new market-data WebSocket endpoint
- in `0.3.5`, the new WebSocket endpoint is used by default
- to use the older endpoint on `0.3.5`, pass `socket_v2=False`
- for versions prior to `0.3.5`, no flag is required

<a id="page-release-notes--version-034"></a>
### Version `0.3.4`

Features and enhancements:

- order tagging added to place-order, multi-order, and flexi-order flows
- get-order retrieval enhanced with tag filtering
- realtime order update import flow improved

<a id="page-release-notes--version-031"></a>
### Version `0.3.1`

Breaking changes:

- `.env`-based TOTP and OTP authentication support added
- all prices and monetary values moved to integer paise instead of floating-point rupees
- Trading API request structures updated

Related:

- [Trading Overview](#page-trading-orders-orders)

<a id="page-release-notes--version-025"></a>
### Version `0.2.5`

Features:

- TOTP authentication
- portfolio APIs for holdings, positions, and funds
- trading APIs for place, modify, cancel, and order tracking
- support for multiple execution strategies including limit, IOC, iceberg, and stoploss

<a id="page-release-notes--version-011"></a>
### Version `0.1.1`

Initial release:

- historical market data
- live market quotes including depth
- realtime market data through WebSockets
- option chain data
- terminal authentication with 2FA

<a id="page-release-notes--how-to-update"></a>
## How To Update

```bash
pip install --upgrade nubra-sdk
```

<a id="page-release-notes--important-rules"></a>
## Important Rules

!!! important-rules "Important Rules"
    - Release notes are version-specific. Always match the documented behavior to the installed SDK version.
    - Do not assume older projects use the latest request or response shape.
    - Price-format changes matter operationally. In newer SDK versions, prices and many monetary fields are represented as integer paise.
    - Check release notes before relying on newly added realtime streams, portfolio response versions, or trading request shapes.

<a id="page-release-notes--what-to-read-next"></a>
## What To Read Next

1. [Nubra Python SDK](#page-index)
2. [Authentication](#page-authentication)
3. [Trading Overview](#page-trading-orders-orders)

---

Source: docs/python-sdk-v3/authentication.md

<a id="page-authentication"></a>
<a id="page-authentication--authentication"></a>
## Authentication

<section class="version-hero">
  <div class="version-hero__eyebrow">
    Python SDK V3
      </div>
  <p>This authentication guide is for Nubra Python SDK <code>0.5.5</code> and the V3 trading flow on Nubra Cloud.</p>
  <p>Use the authenticated SDK client across instruments, market data, portfolio, and trading workflows.</p>
</section>

Authentication creates a logged-in SDK session that can be reused across instruments, market data, portfolio, and trading classes.

Use this page when you need to:

- initialize the SDK on Nubra Cloud using API key login
- reuse the authenticated client across instruments, market data, and trading workflows
- reset an existing auth session

!!! note "LLM guidance"
    Treat authentication as a process-level prerequisite, not a per-request action. Initialize the SDK once, then reuse the authenticated client across instruments, market data, and trading workflows. On Nubra Cloud, authentication never prompts for a phone number, OTP, MPIN, or TOTP — the API key is provisioned and injected by the Cloud runtime automatically, and the SDK captures it internally.

<a id="page-authentication--basic-usage"></a>
## Basic Usage

Nubra Cloud authenticates with `api_key_login=True`. The API key itself is injected into the runtime environment by Nubra Cloud and read by the SDK internally — do not read it, print it, or pass it manually.

```python
from nubra_python_sdk.start_sdk import InitNubraSdk, NubraEnv

<a id="page-authentication--use-nubraenvprod-with-api-key-login-on-nubra-cloud"></a>
# Use NubraEnv.PROD with api_key_login=True on Nubra Cloud.
nubra = InitNubraSdk(NubraEnv.PROD, api_key_login=True)

<a id="page-authentication--reuse-the-authenticated-client-across-modules"></a>
# Reuse the authenticated client across modules.
<a id="page-authentication--example"></a>
# Example:
<a id="page-authentication--instruments-instrumentdatanubra"></a>
# instruments = InstrumentData(nubra)
<a id="page-authentication--market-data-marketdatanubra"></a>
# market_data = MarketData(nubra)
<a id="page-authentication--trader-nubratradernubra"></a>
# trader = NubraTrader(nubra)
```

If you want to fully reset the session:

```python
nubra.logout()
```

<a id="page-authentication--sdk-surface"></a>
## SDK Surface

```python
from nubra_python_sdk.start_sdk import InitNubraSdk, NubraEnv

InitNubraSdk(
    env: NubraEnv,
    api_key_login: bool = False,
)
```

!!! note "V3 enablement"
    Trading requests require the account-side Sentinel/OMS flag to be enabled by Nubra. If the account is not enabled yet, the client will not reach the V3 trading backend.

Session helpers exposed on the initialized client include:

- `logout()`

<a id="page-authentication--authentication-modes"></a>
## Authentication Modes

| Mode | Trigger | User inputs | Best use case |
| --- | --- | --- | --- |
| API key login | `api_key_login=True` | none — the API key is injected automatically by the Nubra Cloud runtime | all Nubra Cloud strategies and integrations |

<a id="page-authentication--session-behavior"></a>
## Session Behavior

Authentication creates a reusable session for the initialized client.

- Reuse the same `nubra` client across SDK modules
- Avoid re-initializing authentication for every small task
- Use `logout()` when you intentionally want to clear the active session

!!! important-rules "Important Rules"
    - Nubra Cloud only runs against `NubraEnv.PROD`. There is no separate sandbox environment.
    - Always initialize with `api_key_login=True`. Phone/OTP, TOTP, and institutional login flows are not used on Nubra Cloud.
    - Never read, print, hardcode, or pass the API key yourself — the Cloud runtime injects it and the SDK captures it internally.
    - `logout()` resets the active session, so the next initialization may require re-running `InitNubraSdk(...)`.
    - After authentication, reuse the initialized client across reference-data, market-data, portfolio, and trading modules.

<a id="page-authentication--what-to-read-next"></a>
## What To Read Next

After authentication, the most common next pages are:

1. [Get Instruments](#page-get-instruments)
2. [Current Price](#page-market-data-current-price)
3. [Place Order](#page-trading-orders-place-order)

---

Source: docs/python-sdk-v3/RateLimits.md

<a id="page-ratelimits"></a>
<a id="page-ratelimits--rate-limits-api-usage"></a>
## Rate Limits & API Usage

<section class="version-hero">
  <div class="version-hero__eyebrow">
    Python SDK V3
      </div>
  <p>These limits apply when using Nubra Python SDK <code>0.5.5</code> and V3 payloads.</p>
  <p>Use this page when sizing traffic for your Nubra Cloud strategy or integration.</p>
</section>

This page defines the throughput constraints and operational usage rules that client code should follow when using the Nubra Python SDK. Respecting these limits is important for stable trading execution, reliable market-data access, and compliant production behavior.

<a id="page-ratelimits--what-this-page-covers"></a>
## What This Page Covers

This page covers limits and usage guidance for:

- trading APIs
- historical data access
- live WebSocket market-data subscriptions

!!! note "LLM guidance"
    Generated code should centralize throttling instead of making uncontrolled per-widget or per-function requests. Use streaming where appropriate, and avoid bursty polling patterns for live workflows.

<a id="page-ratelimits--published-limits"></a>
## Published Limits

| API Category | Limit | Scope |
| --- | --- | --- |
| Trading APIs | 10 operations per second | per IP, standard unregistered algo guidance |
| Historical Data usage | 60 requests per minute | analytical access |
| Live WebSocket streams | weight-based | per session |

<a id="page-ratelimits--quick-interpretation"></a>
## Quick Interpretation

Use these limits as the first implementation baseline:

- **Trading** should stay within `10 ops/sec` unless you have approved higher throughput.
- **Historical data** should be rate-limited and batched thoughtfully.
- **Live market data** should prefer WebSocket subscriptions instead of aggressive polling.

<a id="page-ratelimits--trading-api-limits"></a>
## Trading API Limits

The core trading APIs such as place, modify, and cancel are optimized for low-latency execution and are subject to operational and exchange-facing limits.

- Standard production guidance for unregistered algorithms is **10 order operations per second**
- Limits are enforced **per IP address**
- Higher throughput requires formal approval

<a id="page-ratelimits--historical-data-limits"></a>
## Historical Data Limits

Historical data access over REST is limited to:

- **60 requests per minute**

This limit is intended for research, analytics, and backtesting workloads. If your application needs repeated time-series access, cache results locally and avoid re-fetching the same windows unnecessarily.

<a id="page-ratelimits--live-market-data-limits"></a>
## Live Market Data Limits

Live market-data subscriptions over WebSocket are governed by a **weight-based session model**.

- Each stream type consumes a defined number of weight points
- The allowed total weight is enforced per session
- Requests that exceed the remaining session weight are rejected
- Unsubscribing from streams frees capacity for new subscriptions

Use WebSocket subscriptions for live dashboards and active monitoring instead of repeated REST polling.

For detailed stream weights and session limits, see [Subscription Limits](#page-realtime-data-subscription-limits).

<a id="page-ratelimits--algo-registration-for-higher-limits"></a>
## Algo Registration For Higher Limits

If your production strategy needs throughput above the standard unregistered trading guidance, the algorithm must be formally registered through Nubra.

To discuss algo registration and approved higher limits, contact:

- **support@nubra.io**

<a id="page-ratelimits--implementation-patterns"></a>
## Implementation Patterns

Use these patterns when building clients with the SDK:

- centralize throttling in one helper or request manager
- batch reads where the SDK supports grouped or filtered requests
- prefer subscriptions over repeated live polling
- unsubscribe from unused streams to recover WebSocket weight

<a id="page-ratelimits--common-failure-patterns"></a>
## Common Failure Patterns

Avoid these patterns:

- one-request-per-widget polling for dashboards
- assuming higher throughput is available without formal algo registration
- opening more WebSocket subscriptions than the current session weight allows
- retry loops that resend requests immediately without backoff

!!! important-rules "Important Rules"
    - Trading guidance for unregistered algorithms is `10 operations per second` per IP address.
    - Historical data usage is limited to `60 requests per minute`.
    - Live market-data subscriptions are governed by a session-level weight model, not a simple request count.
    - Subscription requests that exceed available weight are rejected until existing streams are removed.
    - Use WebSocket for live monitoring workflows instead of aggressive REST polling.
    - If your strategy needs higher production throughput, complete algo registration before scaling request rates.

<a id="page-ratelimits--what-to-read-next"></a>
## What To Read Next

The most relevant follow-up pages are:

1. [Historical Market Data](#page-market-data-historical-market-data)
2. [Realtime Data](#page-realtime-data-realtime-data)
3. [Place Order](#page-trading-orders-place-order)
4. [Modify Order](#page-trading-orders-modify-order)
5. [Cancel Order](#page-trading-orders-cancel-order)

---

Source: docs/python-sdk-v3/get-instruments.md

<a id="page-get-instruments"></a>
<a id="page-get-instruments--get-instruments"></a>
## Get Instruments

<section class="version-hero">
  <div class="version-hero__eyebrow">
    Python SDK V3
      </div>
  <p>Use this reference-data page when building with Nubra Python SDK <code>0.5.5</code> and V3 payloads.</p>
  <p>The resolved instruments, <code>ref_id</code> values, and exchange filters here feed directly into downstream V3 order, margin, and realtime examples.</p>
</section>

Use `InstrumentData` to resolve tradable instruments and fetch the instruments master as a pandas DataFrame. This is the main reference page to use before generating quote, market-data, WebSocket, or order code.

<a id="page-get-instruments--what-this-page-covers"></a>
## What This Page Covers

This page covers two reference-data sources:

- **Instruments Master**
  Tradable exchange instruments such as stocks, futures, and options.
- **Index Master**
  Public index metadata such as NIFTY and BANKNIFTY.

Use the **Instruments Master** for orders, quotes, and WebSocket subscriptions.  
Use the **Index Master** for index-aware logic, dashboards, and symbol mapping.

!!! note "LLM guidance"
    Use this page before generating order or quote examples. Do not invent `ref_id` values from symbols. Resolve the instrument first, then carry `ref_id`, `tick_size`, and `lot_size` into downstream workflows.

<a id="page-get-instruments--when-to-use-this-page"></a>
## When To Use This Page

Use this page when you need to:

- resolve a trading symbol into a Nubra instrument record
- fetch `ref_id` for quote and trading workflows
- inspect `lot_size`, `tick_size`, expiry, and option metadata
- filter instruments by exchange, asset, derivative type, or option fields
- fetch supported index metadata

<a id="page-get-instruments--basic-usage"></a>
## Basic Usage

The SDK automatically fetches the tradable instruments master and keeps it available locally as a pandas DataFrame. This gives you a local source for market-data and trading workflows without repeated manual lookups.

!!! tip "Exchange behavior"
    `exchange` can be `NSE`, `BSE`, or `MCX`.
    If you do not pass an exchange, the default is `NSE`.

```python
from nubra_python_sdk.refdata.instruments import InstrumentData
from nubra_python_sdk.start_sdk import InitNubraSdk, NubraEnv

<a id="page-get-instruments--initialize-the-sdk-client"></a>
# Initialize the SDK client.
<a id="page-get-instruments--use-nubraenvprod-with-api-key-login-on-nubra-cloud"></a>
# Use NubraEnv.PROD with api_key_login=True on Nubra Cloud.
nubra = InitNubraSdk(NubraEnv.PROD, api_key_login=True)

instruments = InstrumentData(nubra)

<a id="page-get-instruments--get-all-nse-instruments-as-a-pandas-dataframe"></a>
# Get all NSE instruments as a pandas DataFrame.
instruments_df = instruments.get_instruments_dataframe(exchange="NSE")
print(f"Total instruments: {len(instruments_df)}")

<a id="page-get-instruments--get-one-instrument-by-ref-id"></a>
# Get one instrument by ref_id.
instrument = instruments.get_instrument_by_ref_id(71878, exchange="NSE")
print(instrument)

<a id="page-get-instruments--get-one-instrument-by-exchange-trading-symbol"></a>
# Get one instrument by exchange trading symbol.
instrument = instruments.get_instrument_by_symbol("HDFCBANK", exchange="NSE")
print(instrument)

<a id="page-get-instruments--get-one-instrument-by-nubra-internal-name"></a>
# Get one instrument by Nubra internal name.
instrument = instruments.get_instrument_by_nubra_name("STOCK_HDFCBANK.NSECM", exchange="NSE")
print(instrument)

<a id="page-get-instruments--fetch-matching-instruments-with-structured-filters"></a>
# Fetch matching instruments with structured filters.
matches = instruments.get_instruments_by_pattern([
    {
        "exchange": "NSE",
        "asset": "NIFTY",
        "derivative_type": "OPT",
        "expiry": "20260217",
        "strike_price": "2580000",
        "option_type": "CE",
        "asset_type": "INDEX_FO"
    }
])
print(matches)
```

Keep the same client initialization pattern throughout downstream order examples. The account-side Sentinel/OMS flag must also be enabled for V3 trading requests.

<a id="page-get-instruments--exchange-examples"></a>
### Exchange Examples

Use the same methods for `NSE`, `BSE`, and `MCX`. The only change is the `exchange` you pass.

=== "NSE"

    ```python
    from nubra_python_sdk.refdata.instruments import InstrumentData
    from nubra_python_sdk.start_sdk import InitNubraSdk, NubraEnv

    nubra = InitNubraSdk(NubraEnv.PROD, api_key_login=True)
    instruments = InstrumentData(nubra)

    nse_df = instruments.get_instruments_dataframe(exchange="NSE")
    print(nse_df.tail(10))

    hdfc = instruments.get_instrument_by_symbol("HDFCBANK", exchange="NSE")
    print(hdfc)
    ```

=== "BSE"

    ```python
    from nubra_python_sdk.refdata.instruments import InstrumentData
    from nubra_python_sdk.start_sdk import InitNubraSdk, NubraEnv

    nubra = InitNubraSdk(NubraEnv.PROD, api_key_login=True)
    instruments = InstrumentData(nubra)

    bse_df = instruments.get_instruments_dataframe(exchange="BSE")
    print(bse_df.tail(10))

    hdfc = instruments.get_instrument_by_symbol("HDFCBANK", exchange="BSE")
    print(hdfc)
    ```

=== "MCX"

    ```python
    from nubra_python_sdk.refdata.instruments import InstrumentData
    from nubra_python_sdk.start_sdk import InitNubraSdk, NubraEnv

    nubra = InitNubraSdk(NubraEnv.PROD, api_key_login=True)
    instruments = InstrumentData(nubra)

    mcx_df = instruments.get_instruments_dataframe(exchange="MCX")
    print(mcx_df.tail(10))

    crudeoil_rows = mcx_df[mcx_df["asset"] == "CRUDEOIL"]
    print(crudeoil_rows.tail(10))
    ```

<a id="page-get-instruments--main-methods"></a>
## Main Methods

| Method | Input | Returns | Best use case |
| --- | --- | --- | --- |
| `get_instruments_dataframe()` | optional `exchange` | pandas DataFrame | local filtering and dashboards |
| `get_instrument_by_ref_id()` | `ref_id`, optional `exchange` | one instrument object | quote and trade lookups |
| `get_instrument_by_symbol()` | trading symbol | one instrument object | common stock or derivative lookup |
| `get_instrument_by_nubra_name()` | Nubra internal name, optional `exchange` | one instrument object | internal mappings |
| `get_instruments()` | structured filters | filtered result set | scanners and discovery |
| `get_instruments_by_pattern()` | list of request dictionaries | filtered result set | deterministic batch lookup |

<a id="page-get-instruments--response-fields"></a>
## Response Fields

These fields are commonly used in downstream workflows:

| Field | Type | Nullable | Meaning |
| --- | --- | ---: | --- |
| `ref_id` | `int` | no | Nubra internal instrument identifier used by other APIs |
| `stock_name` | `str` | no | trading symbol |
| `nubra_name` | `str` | no | Nubra internal instrument name |
| `asset` | `str` | no | underlying asset name |
| `exchange` | `str` | no | exchange |
| `derivative_type` | `str` | yes | broad instrument category |
| `asset_type` | `str` | yes | grouping such as `STOCKS` or `INDEX_FO` |
| `expiry` | `int` | yes | derivative expiry |
| `strike_price` | `int` | yes | strike in exchange-native units |
| `option_type` | `str` | yes | `CE`, `PE`, or non-option marker |
| `lot_size` | `int` | yes | minimum tradable quantity |
| `tick_size` | `int` | yes | minimum price increment |
| `underlying_prev_close` | `int` | yes | underlying previous close |

<a id="page-get-instruments--reference-response-shape"></a>
## Reference Response Shape

```python
class Instrument:
    ref_id: int
    strike_price: int
    option_type: str
    token: int
    stock_name: str
    nubra_name: str
    lot_size: int
    asset: str
    expiry: int
    exchange: str
    derivative_type: str
    isin: str
    asset_type: str
    tick_size: int
    underlying_prev_close: int
```

<a id="page-get-instruments--index-master"></a>
## Index Master

In addition to tradable instruments, Nubra provides a public **Index Master** for supported indices and their metadata.

Use the Index Master for:

- discovering supported indices such as NIFTY and BANKNIFTY
- mapping index names to market-data symbols
- building dashboards and index-aware logic

The Index Master is a **public CSV endpoint** and does not require authentication.

```python
import requests
import csv
from io import StringIO

INDEX_URL = "https://api.nubra.io/public/indexes?format=csv"

def fetch_indices_master():
    response = requests.get(INDEX_URL, timeout=10)
    response.raise_for_status()

    csv_buffer = StringIO(response.text)
    reader = csv.DictReader(csv_buffer)
    return list(reader)

indices = fetch_indices_master()
print(f"Total indices fetched: {len(indices)}")
print(indices)
```

<a id="page-get-instruments--rules-and-best-practices"></a>
## Rules And Best Practices

- Resolve the instrument before placing orders or calling quote APIs.
- Use `ref_id` for quote and order workflows when possible.
- Persist `lot_size` and `tick_size` with the selected instrument.
- Treat the Index Master as metadata only, not as tradable instruments.
- Refresh local caches periodically if your workflow depends on daily contract changes.

!!! important-rules "Important Rules"
    - Resolve instruments here before calling market-data or trading workflows.
    - `ref_id` is required in several downstream quote, market-data, real-time, and trading workflows.
    - `exchange` can be `NSE`, `BSE`, or `MCX`.
    - `get_instruments_dataframe()` loads **NSE** instruments by default.
    - Pass `exchange="BSE"` or `exchange="MCX"` explicitly when you want those instrument masters.
    - `get_instrument_by_ref_id()` can resolve globally when `exchange` is omitted, but pass `exchange` explicitly when you want deterministic exchange-specific lookups.
    - `get_instrument_by_nubra_name()` and `get_instrument_by_symbol()` default to the NSE instrument maps when `exchange` is omitted.
    - The instruments master is intended for currently tradable instruments and live workflow metadata.
    - Use fields such as `lot_size`, `tick_size`, `expiry`, `option_type`, and `asset_type` for validation and order construction.
    - For derivative rows, the `asset` column is the underlying name to carry into option-chain snapshot or realtime option subscriptions.
    - Do not hardcode instrument assumptions when symbol resolution is available through the SDK.

<a id="page-get-instruments--what-to-read-next"></a>
## What To Read Next

After instrument resolution, the most common next pages are:

1. [Current Price](#page-market-data-current-price)
2. [Market Quotes](#page-market-data-market-quotes)
3. [Place Order](#page-trading-orders-place-order)

---

Source: docs/python-sdk-v3/market-data/current-price.md

<a id="page-market-data-current-price"></a>
<a id="page-market-data-current-price--current-price"></a>
## Current Price

`current_price()` returns a lightweight latest-price snapshot for one instrument without order book depth. Use it when you only need the latest traded price, previous close, and percentage change.

This API supports instruments from `NSE`, `BSE`, and `MCX`. If `exchange` is omitted, the SDK uses `NSE`.

<a id="page-market-data-current-price--when-to-use-this-page"></a>
## When To Use This Page

Use this page when you need to:

- fetch a quick latest-price snapshot for one symbol
- show top-line prices in dashboards or simple monitoring tools
- check price movement from the previous close
- avoid the heavier market-quote response when depth is not needed

!!! note "LLM guidance"
    Prefer `current_price()` over full market-quote methods when only the latest price, previous close, and percentage change are needed. Use market quotes only when you need richer quote detail or depth-related fields.

<a id="page-market-data-current-price--basic-usage"></a>
## Basic Usage

=== "NSE"

    ```python
    from nubra_python_sdk.marketdata.market_data import MarketData
    from nubra_python_sdk.start_sdk import InitNubraSdk, NubraEnv

    nubra = InitNubraSdk(NubraEnv.PROD, api_key_login=True)
    market_data = MarketData(nubra)

    nifty_price = market_data.current_price("NIFTY", exchange="NSE")
    reliance_price = market_data.current_price("RELIANCE", exchange="NSE")

    print(nifty_price)
    print(reliance_price)
    ```

=== "BSE"

    ```python
    from nubra_python_sdk.marketdata.market_data import MarketData
    from nubra_python_sdk.start_sdk import InitNubraSdk, NubraEnv

    nubra = InitNubraSdk(NubraEnv.PROD, api_key_login=True)
    market_data = MarketData(nubra)

    sensex_price = market_data.current_price("SENSEX", exchange="BSE")
    hdfc_price = market_data.current_price("HDFCBANK", exchange="BSE")

    print(sensex_price)
    print(hdfc_price)
    ```

=== "MCX"

    ```python
    from nubra_python_sdk.marketdata.market_data import MarketData
    from nubra_python_sdk.start_sdk import InitNubraSdk, NubraEnv

    nubra = InitNubraSdk(NubraEnv.PROD, api_key_login=True)
    market_data = MarketData(nubra)

    crudeoil_price = market_data.current_price("FUT_CRUDEOIL_20260618", exchange="MCX")
    gold_price = market_data.current_price("GOLD", exchange="MCX")

    print(crudeoil_price)
    print(gold_price)
    ```

<a id="page-market-data-current-price--accessing-response-fields"></a>
## Accessing Response Fields

```python
print(f"Message: {nifty_price.message}")
print(f"Exchange: {nifty_price.exchange}")
print(f"Current Price: {nifty_price.price}")
print(f"Previous Close: {nifty_price.prev_close}")
print(f"Change (%): {nifty_price.change}")
```

<a id="page-market-data-current-price--request-contract"></a>
## Request Contract

| Parameter | Type | Required | Example | Meaning |
| --- | --- | ---: | --- | --- |
| `instrument` | `str` | yes | `NIFTY`, `RELIANCE` | instrument symbol |
| `exchange` | enum-like | no | `NSE`, `BSE`, `MCX` | exchange override, defaults to `NSE` |

<a id="page-market-data-current-price--response-shape"></a>
## Response Shape

!!! response-shape "Response Shape"

    ```python
    class CurrentPrice(BaseModel):
        change: Optional[float] = None
        message: str
        exchange: Optional[str] = None
        prev_close: Optional[int] = None
        price: Optional[int] = None
    ```

<a id="page-market-data-current-price--response-contract"></a>
## Response Contract

| Field | Type | Nullable | Unit | Meaning |
| --- | --- | ---: | --- | --- |
| `message` | `str` | no | n/a | response label |
| `exchange` | `str` | yes | n/a | exchange name |
| `price` | `int` | yes | exchange-native integer | latest traded price |
| `prev_close` | `int` | yes | exchange-native integer | previous close |
| `change` | `float` | yes | percent | percentage change from previous close |

<a id="page-market-data-current-price--implementation-notes"></a>
## Implementation Notes

- `change` represents percentage movement from the previous close.
- If your UI needs decimal display values, convert them in the display layer.

!!! important-rules "Important Rules"
    - Use `current_price()` for lightweight latest-price checks, not for full quote depth.
    - `current_price()` supports symbols from `NSE`, `BSE`, and `MCX`.
    - `price` and `prev_close` are returned in exchange-native integer units such as paise for NSE instruments.
    - This is a snapshot response, not a realtime streaming feed.
    - Use the correct symbol for the current environment and exchange.
    - Resolve instruments first when you are unsure about symbol correctness or downstream trading usage.
    - If you need richer quote detail or order-book depth, use [Market Quotes](#page-market-data-market-quotes) instead.

<a id="page-market-data-current-price--what-to-read-next"></a>
## What To Read Next

The most common next pages are:

1. [Get Instruments](#page-get-instruments)
2. [Market Quotes](#page-market-data-market-quotes)
3. [Place Order](#page-trading-orders-place-order)

---

Source: docs/python-sdk-v3/market-data/market-quotes.md

<a id="page-market-data-market-quotes"></a>
<a id="page-market-data-market-quotes--market-quotes"></a>
## Market Quotes

`quote()` returns an order-book snapshot for one instrument. Use it when you need bid and ask depth, last traded price, traded quantity, and volume instead of a lightweight top-line price check.

This API supports instruments resolved from the `NSE`, `BSE`, and `MCX` instrument masters.

<a id="page-market-data-market-quotes--when-to-use-this-page"></a>
## When To Use This Page

Use this page when you need to:

- fetch market depth for a specific instrument
- inspect bid and ask levels
- read last traded price and quantity together with the order book
- build quote widgets or depth-aware trading tools

!!! note "LLM guidance"
    Use `quote()` only when order-book depth is required. If you only need the latest price and percentage change, prefer [Current Price](#page-market-data-current-price).

<a id="page-market-data-market-quotes--basic-usage"></a>
## Basic Usage

=== "NSE"

    ```python
    from nubra_python_sdk.marketdata.market_data import MarketData
    from nubra_python_sdk.refdata.instruments import InstrumentData
    from nubra_python_sdk.start_sdk import InitNubraSdk, NubraEnv

    nubra = InitNubraSdk(NubraEnv.PROD, api_key_login=True)
    instruments = InstrumentData(nubra)
    market_data = MarketData(nubra)

    ref_id = instruments.get_instrument_by_symbol("HDFCBANK", exchange="NSE").ref_id
    quote = market_data.quote(ref_id=ref_id, levels=5)

    print(quote)
    ```

=== "BSE"

    ```python
    from nubra_python_sdk.marketdata.market_data import MarketData
    from nubra_python_sdk.refdata.instruments import InstrumentData
    from nubra_python_sdk.start_sdk import InitNubraSdk, NubraEnv

    nubra = InitNubraSdk(NubraEnv.PROD, api_key_login=True)
    instruments = InstrumentData(nubra)
    market_data = MarketData(nubra)

    ref_id = instruments.get_instrument_by_symbol("HDFCBANK", exchange="BSE").ref_id
    quote = market_data.quote(ref_id=ref_id, levels=5)

    print(quote)
    ```

=== "MCX"

    ```python
    from nubra_python_sdk.marketdata.market_data import MarketData
    from nubra_python_sdk.refdata.instruments import InstrumentData
    from nubra_python_sdk.start_sdk import InitNubraSdk, NubraEnv

    nubra = InitNubraSdk(NubraEnv.PROD, api_key_login=True)
    instruments = InstrumentData(nubra)
    market_data = MarketData(nubra)

    ref_id = instruments.get_instrument_by_symbol("FUT_CRUDEOIL_20260618", exchange="MCX").ref_id
    quote = market_data.quote(ref_id=ref_id, levels=5)

    print(quote)
    ```

<a id="page-market-data-market-quotes--accessing-response-fields"></a>
## Accessing Response Fields

```python
order_book = quote.orderBook

print(f"Reference ID: {order_book.ref_id}")
print(f"Timestamp: {order_book.timestamp}")
print(f"Last Traded Price: {order_book.last_traded_price}")
print(f"Last Traded Quantity: {order_book.last_traded_quantity}")
print(f"Volume: {order_book.volume}")
print(f"Bid Levels: {len(order_book.bid)}")
print(f"Ask Levels: {len(order_book.ask)}")

for bid in order_book.bid:
    print(f"Bid price={bid.price} quantity={bid.quantity} orders={bid.num_orders}")

for ask in order_book.ask:
    print(f"Ask price={ask.price} quantity={ask.quantity} orders={ask.num_orders}")
```

<a id="page-market-data-market-quotes--request-contract"></a>
## Request Contract

| Parameter | Type | Required | Example | Meaning |
| --- | --- | ---: | --- | --- |
| `ref_id` | `int` | yes | `69353` | Nubra instrument reference ID |
| `levels` | `int` | yes | `5` | order-book depth to fetch, typically from `1` to `20` |

<a id="page-market-data-market-quotes--response-shape"></a>
## Response Shape

!!! response-shape "Response Shape"

    ```python
    class OrderBookWrapper:
        orderBook: OrderBook
    
    class OrderBook:
        ref_id: int
        timestamp: int
        bid: list[OrderLevel]
        ask: list[OrderLevel]
        last_traded_price: int
        last_traded_quantity: int
        volume: int
    
    class OrderLevel:
        price: int
        quantity: int
        num_orders: int
    ```

<a id="page-market-data-market-quotes--response-contract"></a>
## Response Contract

| Field | Type | Nullable | Meaning |
| --- | --- | ---: | --- |
| `orderBook` | `OrderBook` | no | quote response container |
| `orderBook.ref_id` | `int` | no | instrument reference ID |
| `orderBook.timestamp` | `int` | no | quote timestamp |
| `orderBook.bid` | `list[OrderLevel]` | yes | bid-side depth |
| `orderBook.ask` | `list[OrderLevel]` | yes | ask-side depth |
| `orderBook.last_traded_price` | `int` | yes | last traded price |
| `orderBook.last_traded_quantity` | `int` | yes | last traded quantity |
| `orderBook.volume` | `int` | yes | traded volume |

<a id="page-market-data-market-quotes--implementation-notes"></a>
## Implementation Notes

- Use smaller depth values when full 20-level depth is not necessary.
- Bid levels are ordered from highest to lowest price.
- Ask levels are ordered from lowest to highest price.

!!! important-rules "Important Rules"
    - `quote()` requires a valid `ref_id`, not just a trading symbol.
    - `quote()` can be used with `ref_id` values resolved from `NSE`, `BSE`, or `MCX`.
    - Resolve instruments first instead of hardcoding `ref_id` values across environments.
    - `levels` controls quote depth and should stay within the supported range, typically `1` to `20`.
    - `last_traded_price` and order-book prices are returned in exchange-native integer units such as paise for NSE instruments.
    - This is a snapshot response, not a realtime streaming feed.
    - Use [Current Price](#page-market-data-current-price) instead of `quote()` when you do not need order-book depth.

<a id="page-market-data-market-quotes--what-to-read-next"></a>
## What To Read Next

The most common next pages are:

1. [Get Instruments](#page-get-instruments)
2. [Current Price](#page-market-data-current-price)
3. [Option Chain](#page-market-data-option-chain)
4. [Place Order](#page-trading-orders-place-order)

---

Source: docs/python-sdk-v3/market-data/historical-market-data.md

<a id="page-market-data-historical-market-data"></a>
<a id="page-market-data-historical-market-data--historical-market-data"></a>
## Historical Market Data

`historical_data()` returns time-series data such as OHLC candles, volume, open interest, and selected analytics fields across a requested time range.

Historical market-data requests can be made for supported `NSE`, `BSE`, and `MCX` instruments.

<a id="page-market-data-historical-market-data--when-to-use-this-page"></a>
## When To Use This Page

Use this page when you need to:

- fetch historical candles for stocks, indices, futures, or options
- retrieve one or more fields across a time window
- run analytics, backtests, or charting workflows
- request options Greeks or OI-related history when supported

!!! note "LLM guidance"
    Use `historical_data()` for time-windowed analytics and intraday OHLC series, not for live quote snapshots or order-book checks. Keep request ranges and intervals aligned with the documented rate and retention constraints.
    `values` maps symbols to `StockChart` objects, not plain dict payloads, so access all requested series via attributes such as `stock.open`, `stock.close`, `stock.delta`, or `stock.cumulative_oi`. Each returned series is a typed list of points with nanosecond timestamps, where most price and cumulative fields use `TimeSeriesPoint(timestamp, value)` and Greeks or IV-style fields use `TickPoint(timestamp, value)`. For cumulative fields such as volume or OI, compute per-interval changes with `diff()` instead of treating each point as an interval value. For `cumulative_volume`, day-and-higher intervals can usually be consumed as-is, but intervals below `1d` should be differenced across the full cumulative series from the first returned row, regardless of whether `intraDay` is `True` or `False`.

<a id="page-market-data-historical-market-data--basic-usage"></a>
## Basic Usage

```python
from nubra_python_sdk.marketdata.market_data import MarketData
from nubra_python_sdk.start_sdk import InitNubraSdk, NubraEnv

nubra = InitNubraSdk(NubraEnv.PROD, api_key_login=True)
market_data = MarketData(nubra)

result = market_data.historical_data({
    "exchange": "NSE",
    "type": "STOCK",
    "values": ["ASIANPAINT", "TATAMOTORS"],
    "fields": ["open", "high", "low", "close", "cumulative_volume"],
    "startDate": "2025-04-19T11:01:57.000Z",
    "endDate": "2025-04-24T06:13:57.000Z",
    "interval": "1d",
    "intraDay": False,
    "realTime": False
})

print(result)
print(result.market_time)
```

<a id="page-market-data-historical-market-data--accessing-response-fields"></a>
## Accessing Response Fields

```python
for data in result.result:
    print(data.exchange, data.type)
    for stock_data in data.values:
        for symbol, values in stock_data.items():
            print(symbol)
            print(values.close)
            print(values.high)
            print(values.low)
            print(values.open)
            print(values.cumulative_volume)
```

<a id="page-market-data-historical-market-data--sdk-surface"></a>
## SDK Surface

```python
from nubra_python_sdk.marketdata.market_data import MarketData

MarketData.historical_data(request: dict)
```

<a id="page-market-data-historical-market-data--request-contract"></a>
## Request Contract

| Attribute | Data Type | Description |
| --- | --- | --- |
| `exchange` | `String` | Exchange name such as `NSE`, `BSE`, or `MCX` |
| `type` | `String` | `"STOCK"`, `"INDEX"`, `"OPT"`, or `"FUT"` |
| `values` | `List[str]` | One or more instrument symbols such as `["ASIANPAINT","TATAMOTORS"]`, `["HDFCBANK25MAY2380CE"]`, or `["NIFTY2550822400PE"]` |
| `fields` | `List[str]` | One or more fields such as `["open","high","low","close","tick_volume","cumulative_volume","cumulative_volume_premium","cumulative_oi","cumulative_call_oi","cumulative_put_oi","cumulative_fut_oi","l1bid","l1ask","theta","delta","gamma","vega","iv_bid","iv_ask","iv_mid","cumulative_volume_delta"]` |
| `startDate` | `str` | Start datetime in a format such as `"2025-04-19T11:01:57.000Z"` |
| `endDate` | `str` | End datetime in a format such as `"2025-04-24T06:13:57.000Z"` |
| `interval` | `str` | Interval can be `"1s"`, `"1m"`, `"2m"`, `"3m"`, `"5m"`, `"15m"`, `"30m"`, `"1h"`, `"1d"`, `"1w"`, or `"1mth"` |
| `intraDay` | `bool` | If `True`, `startDate` is the current date |
| `realTime` | `bool` | To be declared |

Supported intervals include:

- `1s`: 1 second candles
- `1m`: 1 minute candles
- `2m`: 2 minute candles
- `3m`: 3 minute candles
- `5m`: 5 minute candles
- `15m`: 15 minute candles
- `30m`: 30 minute candles
- `1h`: 1 hour candles
- `1d`: 1 day candles
- `1w`: 1 week candles
- `1mth`: 1 month candles

<a id="page-market-data-historical-market-data--response-shape"></a>
## Response Shape

!!! response-shape "Response Shape"

    ```python
    class MarketChartsResponse:
        market_time: str
        message: str
        result: list[ChartData]
    
    class ChartData:
        exchange: str
        type: str
        values: list[dict[str, StockChart]]
    
    class StockChart:
        open: list[TimeSeriesPoint] | None
        high: list[TimeSeriesPoint] | None
        low: list[TimeSeriesPoint] | None
        close: list[TimeSeriesPoint] | None
        cumulative_volume: list[TimeSeriesPoint] | None
        cumulative_oi: list[TimeSeriesPoint] | None
        theta: list[TickPoint] | None
        delta: list[TickPoint] | None
        gamma: list[TickPoint] | None
        vega: list[TickPoint] | None
        iv_mid: list[TickPoint] | None
    
    class TimeSeriesPoint:
        timestamp: int
        value: int
    
    class TickPoint:
        timestamp: int | None
        value: float | None
    ```

<a id="page-market-data-historical-market-data--response-contract"></a>
## Response Contract

| Field | Type | Nullable | Meaning |
| --- | --- | ---: | --- |
| `market_time` | `str` | no | current market timestamp |
| `message` | `str` | no | response label |
| `result` | `list[ChartData]` | yes | grouped historical response |
| `result[].exchange` | `str` | no | exchange name |
| `result[].type` | `str` | no | requested instrument type |
| `result[].values` | `list[dict]` | yes | symbol-to-series mapping |

<a id="page-market-data-historical-market-data--time-and-interval-notes"></a>
## Time And Interval Notes

- Intervals below `1d` generally provide the last 3 months of data.
- Intervals `1d` and above can go much further back for supported instruments.
- The `1s` interval is a special case and is limited to a recent short window.
- Use UTC timestamps in request payloads.
- When `intraDay=True`, the request uses the current trading day and returns that day's series at the selected interval.

<a id="page-market-data-historical-market-data--example-patterns"></a>
## Example Patterns

Typical use cases include:

- stocks and indices OHLC history
- option history with OI and Greeks
- converting the SDK response into pandas DataFrames

If you need to query heavily, review [Rate Limits & API Usage](#page-ratelimits) before scaling usage.

<a id="page-market-data-historical-market-data--historical-data-examples"></a>
## Historical Data Examples

Below are ready-to-use examples showing how to query historical data for different asset types.

<a id="page-market-data-historical-market-data--expired-options-data"></a>
### Expired Options Data

```python
import pandas as pd
from nubra_python_sdk.marketdata.market_data import MarketData
from nubra_python_sdk.start_sdk import InitNubraSdk, NubraEnv

pd.set_option("display.max_columns", None)
pd.set_option("display.max_rows", 1000)
pd.set_option("display.max_colwidth", None)
pd.set_option("display.width", 0)

nubra = InitNubraSdk(NubraEnv.PROD, api_key_login=True)
md_instance = MarketData(nubra)

instruments = ["NIFTY2611326000CE", "NIFTY25D2326000CE"]
response = md_instance.historical_data({
    "exchange": "NSE",
    "type": "OPT",
    "values": instruments,
    "fields": [
        "open", "high", "low", "close", "cumulative_volume",
        "theta", "delta", "gamma", "vega", "iv_mid", "cumulative_oi"
    ],
    "startDate": "2025-12-01T11:01:57.000Z",
    "endDate": "2026-01-14T06:13:57.000Z",
    "interval": "1d",
    "intraDay": False,
    "realTime": False
})

def tsp_list_to_series(tsp_list):
    return pd.Series(
        data=[p.value for p in tsp_list],
        index=pd.to_datetime([p.timestamp for p in tsp_list], unit="ns")
    )

dfs = {}
for instrument_dict in response.result[0].values:
    for symbol, stock_chart in instrument_dict.items():
        df = pd.DataFrame({
            "open": tsp_list_to_series(stock_chart.open),
            "high": tsp_list_to_series(stock_chart.high),
            "low": tsp_list_to_series(stock_chart.low),
            "close": tsp_list_to_series(stock_chart.close),
            "volume": tsp_list_to_series(stock_chart.cumulative_volume),
            "theta": tsp_list_to_series(stock_chart.theta),
            "delta": tsp_list_to_series(stock_chart.delta),
            "gamma": tsp_list_to_series(stock_chart.gamma),
            "vega": tsp_list_to_series(stock_chart.vega),
            "iv_mid": tsp_list_to_series(stock_chart.iv_mid),
            "cumulative_oi": tsp_list_to_series(stock_chart.cumulative_oi),
        })
        df.sort_index(inplace=True)
        df["symbol"] = symbol
        dfs[symbol] = df

print(f"{instruments[0]} Historical data with greeks")
print(dfs[instruments[0]].head())
print()
print(f"{instruments[1]} Historical data with greeks")
print(dfs[instruments[1]].head())
```

Replace the instruments with expired option symbols from the last 3 months.

<a id="page-market-data-historical-market-data--indices-data"></a>
### Indices Data

```python
import pandas as pd
from nubra_python_sdk.marketdata.market_data import MarketData
from nubra_python_sdk.start_sdk import InitNubraSdk, NubraEnv

nubra = InitNubraSdk(NubraEnv.PROD, api_key_login=True)
md_instance = MarketData(nubra)

instruments = ["NIFTY"]
response = md_instance.historical_data({
    "exchange": "NSE",
    "type": "INDEX",
    "values": instruments,
    "fields": ["open", "high", "low", "close", "cumulative_volume"],
    "startDate": "2016-02-01T11:01:57.000Z",
    "endDate": "2026-02-04T06:18:57.000Z",
    "interval": "1mth",
    "intraDay": False,
    "realTime": False
})

def tsp_values(tsp_list):
    return [p.value for p in tsp_list]

dfs = {}
for instrument_dict in response.result[0].values:
    for symbol, stock_chart in instrument_dict.items():
        index = pd.to_datetime(
            [p.timestamp for p in stock_chart.open],
            unit="ns"
        )
        df = pd.DataFrame(
            {
                "open": tsp_values(stock_chart.open),
                "high": tsp_values(stock_chart.high),
                "low": tsp_values(stock_chart.low),
                "close": tsp_values(stock_chart.close),
                "volume": tsp_values(stock_chart.cumulative_volume),
            },
            index=index
        )
        df.sort_index(inplace=True)
        df[["open", "high", "low", "close"]] = df[["open", "high", "low", "close"]].div(100)
        df["symbol"] = symbol
        dfs[symbol] = df

print(dfs["NIFTY"])
```

Change or add index symbols in the `instruments` list.

<a id="page-market-data-historical-market-data--stocks-data"></a>
### Stocks Data

```python
import pandas as pd
from nubra_python_sdk.marketdata.market_data import MarketData
from nubra_python_sdk.start_sdk import InitNubraSdk, NubraEnv

nubra = InitNubraSdk(NubraEnv.PROD, api_key_login=True)
md_instance = MarketData(nubra)

instruments = ["RELIANCE"]
response = md_instance.historical_data({
    "exchange": "NSE",
    "type": "STOCK",
    "values": instruments,
    "fields": ["open", "high", "low", "close", "cumulative_volume"],
    "startDate": "2026-02-05T03:30:00.000Z",
    "endDate": "2026-02-05T11:30:00.000Z",
    "interval": "3m",
    "intraDay": False,
    "realTime": False
})

def tsp_list_to_series(tsp_list):
    idx = pd.to_datetime(
        [p.timestamp for p in tsp_list],
        unit="ns",
        utc=True
    ).tz_convert("Asia/Kolkata")
    return pd.Series(
        data=[p.value for p in tsp_list],
        index=idx
    )

dfs = {}
for instrument_dict in response.result[0].values:
    for symbol, stock_chart in instrument_dict.items():
        df = pd.DataFrame({
            "open": tsp_list_to_series(stock_chart.open),
            "high": tsp_list_to_series(stock_chart.high),
            "low": tsp_list_to_series(stock_chart.low),
            "close": tsp_list_to_series(stock_chart.close),
            "volume": tsp_list_to_series(stock_chart.cumulative_volume),
        })
        df.sort_index(inplace=True)
        df["symbol"] = symbol
        dfs[symbol] = df

print(dfs["RELIANCE"])
```

!!! important-rules "Important Rules"
    - Historical data is rate-limited to `60` API calls per minute. Review [Rate Limits & API Usage](#page-ratelimits) before building large polling or backfill jobs.
    - Historical requests support symbols from `NSE`, `BSE`, and `MCX` where the selected `type`, `values`, and fields are valid.
    - The `values` field supports a batch of up to `5` instruments per request.
    - `startDate` and `endDate` must be provided in UTC.
    - If past history must be included, set `intraDay=False` even when the interval is below `1d`. `intraDay=True` means only the current trading day's data, not prior days.
    - Keep `type`, `values`, and `fields` aligned. Do not request fields that do not apply to the selected instrument type.
    - Prices and many numeric series are returned in exchange-native integer units such as paise for NSE instruments unless your application converts them.
    - When `intraDay=True`, users can fetch the current day's full OHLC or requested fields at the interval they query.
    - Intraday and interval choices affect retention windows and response size.
    - Cache repeated queries when you are requesting the same symbols, windows, or fields.

<a id="page-market-data-historical-market-data--what-to-read-next"></a>
## What To Read Next

The most common next pages are:

1. [Rate Limits & API Usage](#page-ratelimits)
2. [Get Instruments](#page-get-instruments)
3. [Current Price](#page-market-data-current-price)
4. [Option Chain](#page-market-data-option-chain)

---

Source: docs/python-sdk-v3/market-data/option-chain.md

<a id="page-market-data-option-chain"></a>
<a id="page-market-data-option-chain--option-chain"></a>
## Option Chain

`option_chain()` returns the option chain for an underlying instrument. The response includes strike-level calls and puts together with OI, volume, Greeks, top-level price data, and available expiries.

Option-chain snapshot requests support underlyings from `NSE`, `BSE`, and `MCX` where option-chain data is available.

<a id="page-market-data-option-chain--when-to-use-this-page"></a>
## When To Use This Page

Use this page when you need to:

- inspect strikes around the current underlying price
- read OI, IV, Greeks, and volume by strike
- find the at-the-money strike
- work with expiry-aware option analytics

!!! note "LLM guidance"
    Use `option_chain()` for strike-level option analytics and discovery. If you only need one option instrument quote, resolve the instrument and use [Market Quotes](#page-market-data-market-quotes) or [Current Price](#page-market-data-current-price) as appropriate.

<a id="page-market-data-option-chain--basic-usage"></a>
## Basic Usage

=== "NSE"

    ```python
    from nubra_python_sdk.marketdata.market_data import MarketData
    from nubra_python_sdk.start_sdk import InitNubraSdk, NubraEnv

    nubra = InitNubraSdk(NubraEnv.PROD, api_key_login=True)
    market_data = MarketData(nubra)

    result = market_data.option_chain("NIFTY", exchange="NSE")
    print(result)
    ```

=== "BSE"

    ```python
    from nubra_python_sdk.marketdata.market_data import MarketData
    from nubra_python_sdk.start_sdk import InitNubraSdk, NubraEnv

    nubra = InitNubraSdk(NubraEnv.PROD, api_key_login=True)
    market_data = MarketData(nubra)

    result = market_data.option_chain("SENSEX", exchange="BSE")
    print(result)
    ```

=== "MCX"

    ```python
    from nubra_python_sdk.marketdata.market_data import MarketData
    from nubra_python_sdk.start_sdk import InitNubraSdk, NubraEnv

    nubra = InitNubraSdk(NubraEnv.PROD, api_key_login=True)
    market_data = MarketData(nubra)

    result = market_data.option_chain("CRUDEOIL", exchange="MCX")
    print(result)
    ```

<a id="page-market-data-option-chain--accessing-response-fields"></a>
## Accessing Response Fields

```python
chain = result.chain

print(f"Current Price: {chain.current_price}")
print(f"ATM Strike: {chain.at_the_money_strike}")
print(f"Available Expiries: {chain.all_expiries}")

atm_ce = next((opt for opt in chain.ce if opt.strike_price == chain.at_the_money_strike), None)
atm_pe = next((opt for opt in chain.pe if opt.strike_price == chain.at_the_money_strike), None)

if atm_ce:
    print(atm_ce.ref_id, atm_ce.last_traded_price, atm_ce.open_interest, atm_ce.iv)

if atm_pe:
    print(atm_pe.ref_id, atm_pe.last_traded_price, atm_pe.open_interest, atm_pe.iv)
```

<a id="page-market-data-option-chain--request-contract"></a>
## Request Contract

| Parameter | Type | Required | Example | Meaning |
| --- | --- | ---: | --- | --- |
| `instrument` | `str` | yes | `NIFTY` | underlying instrument symbol |
| `expiry` | `str` | no | `20250508` | expiry in `YYYYMMDD` format |
| `exchange` | `str` | no | `NSE`, `BSE`, `MCX` | exchange override, defaults to `NSE` |

<a id="page-market-data-option-chain--response-shape"></a>
## Response Shape

!!! response-shape "Response Shape"

    ```python
    class OptionChainWrapper:
        chain: OptionChain
        message: str
        exchange: str | None
    
    class OptionChain:
        asset: str
        expiry: str | None
        ce: list[OptionData]
        pe: list[OptionData]
        at_the_money_strike: int | None
        current_price: int | None
        all_expiries: list[str]
    
    class OptionData:
        ref_id: int
        timestamp: int
        strike_price: int
        lot_size: int
        last_traded_price: int
        last_traded_price_change: float
        iv: float
        delta: float
        gamma: float
        theta: float
        vega: float
        open_interest: int
        open_interest_change: float
        volume: int
    ```

<a id="page-market-data-option-chain--response-contract"></a>
## Response Contract

| Field | Type | Nullable | Meaning |
| --- | --- | ---: | --- |
| `chain` | `OptionChain` | no | option-chain payload |
| `message` | `str` | no | response label |
| `exchange` | `str` | yes | exchange name |
| `chain.asset` | `str` | no | underlying asset symbol |
| `chain.expiry` | `str` | yes | selected expiry |
| `chain.ce` | `list[OptionData]` | yes | call-side chain |
| `chain.pe` | `list[OptionData]` | yes | put-side chain |
| `chain.at_the_money_strike` | `int` | yes | ATM strike |
| `chain.current_price` | `int` | yes | underlying current price |
| `chain.all_expiries` | `list[str]` | yes | available expiries |

<a id="page-market-data-option-chain--implementation-notes"></a>
## Implementation Notes

- `instrument` refers to the underlying, not the option symbol itself.
- When deriving the underlying from `get_instruments_dataframe()`, use the `asset` column.
- Use `all_expiries` to discover available expiries before choosing one explicitly.
- The `ce` and `pe` arrays expose strike-level call and put data separately.
- `ref_id` values inside the option chain can be used in downstream quote or trading workflows after environment-appropriate resolution.

!!! important-rules "Important Rules"
    - Use the underlying symbol, not an option trading symbol, when calling `option_chain()`.
    - Option-chain snapshots support eligible option underlyings from `NSE`, `BSE`, and `MCX`.
    - Expiry availability can vary, so do not assume a hardcoded expiry will always be present.
    - Use [Get Instruments](#page-get-instruments) to retrieve the latest instrument expiries before selecting an expiry for option-chain or option-contract workflows.
    - Strike and price fields are returned in exchange-native integer units such as paise for NSE instruments unless your application converts them.
    - This is a snapshot response, not a realtime streaming feed.
    - Use option-chain data for strike discovery and analytics, then pass the selected option `ref_id` into downstream quote or trading flows as needed.

<a id="page-market-data-option-chain--what-to-read-next"></a>
## What To Read Next

The most common next pages are:

1. [Get Instruments](#page-get-instruments)
2. [Market Quotes](#page-market-data-market-quotes)
3. [Current Price](#page-market-data-current-price)
4. [Place Order](#page-trading-orders-place-order)

---

Source: docs/python-sdk-v3/market-data/company-fundamentals.md

<a id="page-market-data-company-fundamentals"></a>
<a id="page-market-data-company-fundamentals--company-fundamentals"></a>
## Company Fundamentals

Use the company fundamentals methods on `MarketData` to fetch financial ratios, statements, corporate actions, and shareholding data for listed companies.

These methods support equity symbols such as `INFY`, `TCS`, `RELIANCE`, and `HDFCBANK`.

<a id="page-market-data-company-fundamentals--basic-usage"></a>
## Basic Usage

```python
from nubra_python_sdk.start_sdk import InitNubraSdk, NubraEnv
from nubra_python_sdk.marketdata.market_data import MarketData
from nubra_python_sdk.marketdata.validation import (
    ExchangeEnum,
    FundamentalsTypeEnum,
    ResultTypeEnum,
)

<a id="page-market-data-company-fundamentals--use-nubraenvprod-with-api-key-login-on-nubra-cloud"></a>
# Use NubraEnv.PROD with api_key_login=True on Nubra Cloud.
nubra = InitNubraSdk(NubraEnv.PROD, api_key_login=True)

market_data = MarketData(nubra)

ratios = market_data.key_ratios("INFY")
print("KEY RATIOS:")
print(ratios)

cash_flow = market_data.cash_flow("INFY", limit=5)
print("CASH FLOW:")
print(cash_flow)

balance_sheet = market_data.balance_sheet("HDFCBANK", limit=5)
print("BALANCE SHEET:")
print(balance_sheet)

profit_loss = market_data.profit_loss(
    "RELIANCE",
    result_type=ResultTypeEnum.QUARTERLY,
    limit=8,
)
print("PROFIT AND LOSS:")
print(profit_loss)

actions = market_data.corp_actions("TCS")
print("CORPORATE ACTIONS:")
print(actions)

fincode = ratios.result.keyratios_shareholding.fincode
shareholding = market_data.shareholding_pattern(fincode, limit=4)
print("SHAREHOLDING PATTERN:")
print(shareholding)
```

<a id="page-market-data-company-fundamentals--available-methods"></a>
## Available Methods

| Method | Purpose |
|---|---|
| `key_ratios(symbol, ...)` | Key financial ratios and shareholding summary for a company |
| `cash_flow(symbol, ...)` | Historical cash flow statement rows |
| `balance_sheet(symbol, ...)` | Historical balance sheet rows |
| `profit_loss(symbol, ...)` | Historical profit and loss rows |
| `corp_actions(symbol, ...)` | Corporate actions such as dividend, bonus, split, rights, buyback, merger, and demerger events |
| `shareholding_pattern(fincode, ...)` | Quarterly shareholding breakdown using company `fincode` |

<a id="page-market-data-company-fundamentals--enums"></a>
## Enums

```python
from nubra_python_sdk.marketdata.validation import (
    ExchangeEnum,
    FundamentalsTypeEnum,
    ResultTypeEnum,
)
```

| Enum | Values |
|---|---|
| `ExchangeEnum` | `ExchangeEnum.NSE`, `ExchangeEnum.BSE`, `ExchangeEnum.MCX` |
| `FundamentalsTypeEnum` | `FundamentalsTypeEnum.STANDALONE`, `FundamentalsTypeEnum.CONSOLIDATED` |
| `ResultTypeEnum` | `ResultTypeEnum.ANNUAL`, `ResultTypeEnum.QUARTERLY` |

<a id="page-market-data-company-fundamentals--key-ratios"></a>
## Key Ratios

```python
response = market_data.key_ratios(
    "INFY",
    exchange=ExchangeEnum.NSE,
    peers="TCS,WIPRO",
    fundamentals_type=FundamentalsTypeEnum.CONSOLIDATED,
)

print(response.result.keyratios_shareholding.fincode)
print(response.result.keyratios_shareholding.key_ratios)
print(response)
```

The response includes `result.keyratios_shareholding`, with fields such as:

- `symbol`
- `fincode`
- `key_ratios`
- shareholding summary fields

Use the returned `fincode` when calling `shareholding_pattern()`.

<a id="page-market-data-company-fundamentals--cash-flow"></a>
## Cash Flow

```python
response = market_data.cash_flow(
    "INFY",
    exchange=ExchangeEnum.NSE,
    fundamentals_type=FundamentalsTypeEnum.CONSOLIDATED,
    limit=5,
    offset=0,
)

print(response.result.cash_flow.dates)
print(response.result.cash_flow.data)
print(response)
```

The response includes `result.cash_flow`:

- `dates`: statement periods such as `202603`, `202503`
- `data`: cash flow rows with `label`, `is_key_ratio`, and `values`

<a id="page-market-data-company-fundamentals--balance-sheet"></a>
## Balance Sheet

```python
response = market_data.balance_sheet(
    "HDFCBANK",
    exchange=ExchangeEnum.NSE,
    fundamentals_type=FundamentalsTypeEnum.CONSOLIDATED,
    limit=5,
)

print(response.result.balance_sheet.dates)
print(response.result.balance_sheet.data)
print(response)
```

The response includes `result.balance_sheet`:

- `dates`: statement periods
- `data`: balance sheet rows with `label`, `is_key_ratio`, and `values`

Some bank-specific rows may be `null` for non-bank companies.

<a id="page-market-data-company-fundamentals--profit-and-loss"></a>
## Profit And Loss

```python
annual = market_data.profit_loss(
    "RELIANCE",
    result_type=ResultTypeEnum.ANNUAL,
    limit=5,
)

quarterly = market_data.profit_loss(
    "RELIANCE",
    result_type=ResultTypeEnum.QUARTERLY,
    limit=8,
)

print("ANNUAL PROFIT AND LOSS:")
print(annual)

print("QUARTERLY PROFIT AND LOSS:")
print(quarterly)
```

The response includes `result.profit_loss`:

- `dates`: annual or quarterly periods
- `data`: P&L rows with `label`, `is_key_ratio`, and `values`

Use `ResultTypeEnum.ANNUAL` for annual statements and `ResultTypeEnum.QUARTERLY` for quarterly statements.

<a id="page-market-data-company-fundamentals--corporate-actions"></a>
## Corporate Actions

```python
response = market_data.corp_actions("TCS", exchange=ExchangeEnum.NSE)

for action in response.result.corporate_actions:
    print(action.corp_action_name)
    print(action.action_type)
    print(action.upcoming_event)
    print(action.record_date)

print(response)
```

The response includes `result.corporate_actions`, with fields such as:

- `corp_action_name`
- `action_type`
- `upcoming_event`
- `record_date`
- `execution_date`
- `ratio1`
- `ratio2`
- `dividend_type`

<a id="page-market-data-company-fundamentals--shareholding-pattern"></a>
## Shareholding Pattern

`shareholding_pattern()` takes a company `fincode`, not a symbol.

```python
ratios = market_data.key_ratios("INFY", exchange=ExchangeEnum.NSE)
fincode = ratios.result.keyratios_shareholding.fincode

response = market_data.shareholding_pattern(
    fincode,
    limit=4,
    offset=0,
)

print(response.result.shareholding_pattern.dates)
print(response.result.shareholding_pattern.data)
print(response)
```

The response includes `result.shareholding_pattern`:

- `dates`: quarterly periods
- `data`: shareholding buckets such as promoter, institution, and public/retail categories
- nested `shareholding_children` / `children` data where available

Values are percentages, not absolute share counts.

<a id="page-market-data-company-fundamentals--parameters"></a>
## Parameters

| Parameter | Used By | Description |
|---|---|---|
| `symbol` | `key_ratios`, `cash_flow`, `balance_sheet`, `profit_loss`, `corp_actions` | Equity symbol such as `INFY`, `TCS`, `RELIANCE` |
| `exchange` | Most methods | Optional exchange enum, usually `ExchangeEnum.NSE` or `ExchangeEnum.BSE` |
| `peers` | `key_ratios` | Optional comma-separated peer symbols, such as `"TCS,WIPRO"` |
| `fundamentals_type` | `key_ratios`, `cash_flow`, `balance_sheet`, `profit_loss` | Optional standalone or consolidated result type |
| `result_type` | `profit_loss` | Optional annual or quarterly result type |
| `limit` | Statement/shareholding methods | Number of periods to return |
| `offset` | Statement/shareholding methods | Offset for paginated periods |
| `fincode` | `shareholding_pattern` | Company fincode from `key_ratios()` |

<a id="page-market-data-company-fundamentals--important-rules"></a>
## Important Rules

- Call these methods on `MarketData`.
- Use `key_ratios()` first when you need the `fincode` for `shareholding_pattern()`.
- `limit` and `offset` can be used to fetch specific historical windows.
- Financial statement responses use period keys such as `202603`.
- Rows with `is_key_ratio=True` represent ratio-style values.

<a id="page-market-data-company-fundamentals--what-to-read-next"></a>
## What To Read Next

1. [Market Quotes](#page-market-data-market-quotes)
2. [Historical Market Data](#page-market-data-historical-market-data)
3. [Get Instruments](#page-get-instruments)

---

Source: docs/python-sdk-v3/realtime-data/realtime-data.md

<a id="page-realtime-data-realtime-data"></a>
<a id="page-realtime-data-realtime-data--realtime-data"></a>
## Realtime Data

The Nubra Python SDK provides WebSocket-based realtime market-data streams through `NubraDataSocket`. Use realtime data when you need continuously updating values instead of point-in-time snapshots.

Realtime market-data subscriptions can be built for supported `NSE`, `BSE`, and `MCX` instruments, depending on the stream type and subscription key format.

<a id="page-realtime-data-realtime-data--what-this-page-covers"></a>
## What This Page Covers

This page covers:

- how to initialize the WebSocket client
- how callbacks receive streamed data
- how to subscribe by stream type
- where to find the individual stream pages

!!! note "LLM guidance"
    Realtime pages describe streaming subscriptions, not snapshot APIs. Use these pages when the application needs continuously updating values, event-driven callbacks, or tick-driven behavior. Use snapshot APIs for one-time reads, polling flows, or point-in-time inspection. Subscription keys differ by stream: `index` and `ohlcv` use symbols, `option` uses `ASSET:EXPIRY`, and `orderbook` / `greeks` use instrument `ref_id` values.

<a id="page-realtime-data-realtime-data--available-streams"></a>
## Available Streams

| Stream | Purpose | Page |
| --- | --- | --- |
| Index Data | streaming updates for indices, stocks, and some derivative symbols | [Index Data](#page-realtime-data-index-data) |
| Option Chain Data | streaming option-chain updates by underlying and expiry | [Option Chain Data](#page-realtime-data-optionchain-data) |
| Order Book Data | streaming market depth by `ref_id` | [Order Book Data](#page-realtime-data-orderbook-data) |
| Greeks Data | streaming option Greeks by option `ref_id` | [Greeks Data](#page-realtime-data-greeks-data) |
| OHLCV Data | streaming candle buckets by symbol and interval | [OHLCV Data](#page-realtime-data-ohlcv-data) |

<a id="page-realtime-data-realtime-data--basic-usage"></a>
## Basic Usage

```python
from nubra_python_sdk.ticker import websocketdata
from nubra_python_sdk.start_sdk import InitNubraSdk, NubraEnv

nubra = InitNubraSdk(NubraEnv.PROD, api_key_login=True)

def on_market_data(msg):
    print("[MarketData]", msg)

def on_connect(msg):
    print("[status]", msg)

def on_close(reason):
    print("Closed:", reason)

def on_error(err):
    print("Error:", err)

socket = websocketdata.NubraDataSocket(
    client=nubra,
    on_market_data=on_market_data,
    on_connect=on_connect,
    on_close=on_close,
    on_error=on_error,
)

socket.connect()
socket.subscribe(["NIFTY", "HDFCBANK"], data_type="index", exchange="NSE")
socket.subscribe(["SENSEX"], data_type="index", exchange="BSE")
socket.subscribe(["FUT_CRUDEOIL_20260618"], data_type="index", exchange="MCX")
socket.keep_running()
```

<a id="page-realtime-data-realtime-data--callback-model"></a>
## Callback Model

The WebSocket client can emit:

- `on_market_data` for general market-data reception
- stream-specific callbacks such as `on_index_data`, `on_option_data`, `on_orderbook_data`, `on_ohlcv_data`, and `on_greeks_data`
- lifecycle callbacks such as `on_connect`, `on_close`, and `on_error`

Use stream-specific callbacks when you want a dedicated handler for one stream type. Use `on_market_data` when you want one central receiver.

<a id="page-realtime-data-realtime-data--common-subscription-pattern"></a>
## Common Subscription Pattern

Resolve the `ref_id` variables through the instruments master or option-chain snapshot before subscribing to `orderbook` or `greeks`.

```python
<a id="page-realtime-data-realtime-data--index-subscriptions-use-symbols-plus-exchange"></a>
# Index subscriptions use symbols plus exchange.
socket.subscribe(["NIFTY"], data_type="index", exchange="NSE")
socket.subscribe(["SENSEX"], data_type="index", exchange="BSE")
socket.subscribe(["FUT_CRUDEOIL_20260618"], data_type="index", exchange="MCX")

<a id="page-realtime-data-realtime-data--option-chain-subscriptions-use-assetexpiry-plus-exchange"></a>
# Option-chain subscriptions use ASSET:EXPIRY plus exchange.
socket.subscribe(["NIFTY:20260618"], data_type="option", exchange="NSE")
socket.subscribe(["SENSEX:20260618"], data_type="option", exchange="BSE")
socket.subscribe(["CRUDEOIL:20260618"], data_type="option", exchange="MCX")

<a id="page-realtime-data-realtime-data--orderbook-and-greeks-subscriptions-use-ref-id-values-from-the-matching-exchange"></a>
# Orderbook and Greeks subscriptions use ref_id values from the matching exchange.
socket.subscribe([str(nse_ref_id)], data_type="orderbook")
socket.subscribe([str(bse_ref_id)], data_type="orderbook")
socket.subscribe([str(mcx_ref_id)], data_type="orderbook")
socket.subscribe([nse_option_ref_id], data_type="greeks")
socket.subscribe([bse_option_ref_id], data_type="greeks")
socket.subscribe([mcx_option_ref_id], data_type="greeks")

<a id="page-realtime-data-realtime-data--ohlcv-subscriptions-use-symbols-intervals-and-exchange"></a>
# OHLCV subscriptions use symbols, intervals, and exchange.
socket.subscribe(["NIFTY"], data_type="ohlcv", interval="5m", exchange="NSE")
socket.subscribe(["SENSEX"], data_type="ohlcv", interval="5m", exchange="BSE")
socket.subscribe(["FUT_CRUDEOIL_20260618"], data_type="ohlcv", interval="5m", exchange="MCX")
```

<a id="page-realtime-data-realtime-data--implementation-notes"></a>
## Implementation Notes

- `socket.connect()` starts the connection handshake.
- `socket.keep_running()` blocks the current thread.
- Run the WebSocket in a separate thread or service loop if the main process must continue doing other work.
- Use [Subscription Limits](#page-realtime-data-subscription-limits) to plan stream capacity before scaling subscriptions.

!!! important-rules "Important Rules"
    - Realtime data is a streaming interface, not a snapshot API.
    - Realtime market-data streams support eligible `NSE`, `BSE`, and `MCX` instruments.
    - `keep_running()` blocks the current thread. Run the WebSocket loop outside the main application flow when needed.
    - Use the correct symbols or `ref_id` values for the stream type you are subscribing to.
    - For option-chain and option-Greeks workflows, use [Get Instruments](#page-get-instruments) to retrieve the latest instrument expiries before building expiry keys or resolving option `ref_id` values.
    - Respect session subscription-weight limits. Review [Subscription Limits](#page-realtime-data-subscription-limits) before scaling usage.
    - Use lifecycle callbacks such as `on_error`, `on_connect`, and `on_close` to handle production behavior safely.

<a id="page-realtime-data-realtime-data--what-to-read-next"></a>
## What To Read Next

1. [Subscription Limits](#page-realtime-data-subscription-limits)
2. [Index Data](#page-realtime-data-index-data)
3. [Option Chain Data](#page-realtime-data-optionchain-data)
4. [Order Book Data](#page-realtime-data-orderbook-data)
5. [Greeks Data](#page-realtime-data-greeks-data)
6. [OHLCV Data](#page-realtime-data-ohlcv-data)

---

Source: docs/python-sdk-v3/realtime-data/index-data.md

<a id="page-realtime-data-index-data"></a>
<a id="page-realtime-data-index-data--index-data"></a>
## Index Data

The `index` realtime stream delivers continuously updating market data for indices, equities, and some derivative symbols through WebSocket callbacks.

This stream can be used with supported symbols from `NSE`, `BSE`, and `MCX`.

<a id="page-realtime-data-index-data--when-to-use-this-page"></a>
## When To Use This Page

Use this page when you need to:

- subscribe to streaming index values
- receive tick-driven updates for supported stock symbols
- monitor top-line realtime values without order-book depth

!!! note "LLM guidance"
    This is a realtime stream, not a snapshot response. Use this page when you need continuously updating top-line values for indices, equities, or supported derivative symbols. If you only need one-time reads, use [Current Price](#page-market-data-current-price).

<a id="page-realtime-data-index-data--basic-usage"></a>
## Basic Usage

```python
from nubra_python_sdk.ticker import websocketdata
from nubra_python_sdk.start_sdk import InitNubraSdk, NubraEnv

nubra = InitNubraSdk(NubraEnv.PROD, api_key_login=True)

def on_index_data(msg):
    print("[INDEX]", msg)

def on_connect(msg):
    print("[status]", msg)

def on_close(reason):
    print(f"Closed: {reason}")

def on_error(err):
    print(f"Error: {err}")

socket = websocketdata.NubraDataSocket(
    client=nubra,
    on_index_data=on_index_data,
    on_connect=on_connect,
    on_close=on_close,
    on_error=on_error,
)

socket.connect()
socket.subscribe(["NIFTY", "HDFCBANK"], data_type="index", exchange="NSE")
socket.subscribe(["SENSEX"], data_type="index", exchange="BSE")
socket.subscribe(["FUT_CRUDEOIL_20260618"], data_type="index", exchange="MCX")
socket.keep_running()
```

<a id="page-realtime-data-index-data--subscription-contract"></a>
## Subscription Contract

| Parameter | Type | Required | Meaning |
| --- | --- | ---: | --- |
| `symbols` | `list[str]` | yes | index or supported symbol identifiers |
| `data_type` | `str` | yes | must be `index` |
| `exchange` | `str` | no | exchange override such as `NSE`, `BSE`, or `MCX`; defaults to `NSE` if supported by the stream |

<a id="page-realtime-data-index-data--response-shape"></a>
## Response Shape

!!! response-shape "Response Shape"

    ```python
    class IndexDataWrapper:
        indexname: str
        exchange: str
        timestamp: int
        index_value: int
        high_index_value: int
        low_index_value: int
        volume: int
        changepercent: float
        tick_volume: int
        prev_close: int
        volume_oi: int | None
    ```

<a id="page-realtime-data-index-data--response-contract"></a>
## Response Contract

| Field | Type | Meaning |
| --- | --- | --- |
| `indexname` | `str` | subscribed symbol or index name |
| `exchange` | `str` | exchange name |
| `timestamp` | `int` | event timestamp |
| `index_value` | `int` | current streamed value |
| `high_index_value` | `int` | session high |
| `low_index_value` | `int` | session low |
| `volume` | `int` | traded volume |
| `changepercent` | `float` | percentage change from previous close |
| `tick_volume` | `int` | tick-activity count |
| `prev_close` | `int` | previous close |
| `volume_oi` | `int` | OI-related value when present |

<a id="page-realtime-data-index-data--implementation-notes"></a>
## Implementation Notes

- Despite the name, the `index` stream can emit updates for more than just benchmark indices.
- Use dedicated callbacks when you want stream-specific processing.
- Numeric values are returned in exchange-native units where applicable.

!!! important-rules "Important Rules"
    - This is a realtime stream, not a snapshot API.
    - The `index` stream name does not mean only benchmark indices are supported.
    - The stream can be used with eligible `NSE`, `BSE`, and `MCX` symbols.
    - Use the correct symbol format for the instrument you subscribe to.
    - Respect session subscription-weight limits. Review [Subscription Limits](#page-realtime-data-subscription-limits).

<a id="page-realtime-data-index-data--what-to-read-next"></a>
## What To Read Next

1. [Realtime Data](#page-realtime-data-realtime-data)
2. [Subscription Limits](#page-realtime-data-subscription-limits)
3. [Current Price](#page-market-data-current-price)

---

Source: docs/python-sdk-v3/realtime-data/optionchain-data.md

<a id="page-realtime-data-optionchain-data"></a>
<a id="page-realtime-data-optionchain-data--option-chain-data"></a>
## Option Chain Data

The `option` realtime stream delivers continuously updating option-chain data, including strikes, price data, OI, and Greeks for a selected underlying and expiry.

This stream supports eligible option underlyings from `NSE`, `BSE`, and `MCX`.

!!! note "LLM guidance"
    Use this page when generating streaming option-chain logic for one underlying and expiry key over WebSocket. Use [Option Chain](#page-market-data-option-chain) for one-time snapshot reads instead of a live stream.

<a id="page-realtime-data-optionchain-data--basic-usage"></a>
## Basic Usage

```python
from nubra_python_sdk.ticker import websocketdata
from nubra_python_sdk.start_sdk import InitNubraSdk, NubraEnv

nubra = InitNubraSdk(NubraEnv.PROD, api_key_login=True)

def on_option_data(msg):
    print("[OPTION]", msg)

def on_connect(msg):
    print("[status]", msg)

def on_close(reason):
    print(f"Closed: {reason}")

def on_error(err):
    print(f"Error: {err}")

socket = websocketdata.NubraDataSocket(
    client=nubra,
    on_option_data=on_option_data,
    on_connect=on_connect,
    on_close=on_close,
    on_error=on_error,
)

socket.connect()
socket.subscribe(["NIFTY:20260618"], data_type="option", exchange="NSE")
socket.subscribe(["SENSEX:20260618"], data_type="option", exchange="BSE")
socket.subscribe(["CRUDEOIL:20260618"], data_type="option", exchange="MCX")
socket.keep_running()
```

<a id="page-realtime-data-optionchain-data--subscription-contract"></a>
## Subscription Contract

| Parameter | Type | Required | Meaning |
| --- | --- | ---: | --- |
| `symbols` | `list[str]` | yes | option-chain subscription keys such as `RELIANCE:20250626` |
| `data_type` | `str` | yes | must be `option` |
| `exchange` | `str` | no | exchange override such as `NSE`, `BSE`, or `MCX` |

<a id="page-realtime-data-optionchain-data--response-shape"></a>
## Response Shape

!!! response-shape "Response Shape"

    ```python
    class OptionChainWrapper:
        asset: str
        expiry: str
        at_the_money_strike: int
        current_price: int
        exchange: str
        ce: list[OptionData]
        pe: list[OptionData]
    
    class OptionData:
        ref_id: int
        timestamp: int
        strike_price: int
        lot_size: int
        last_traded_price: int | None
        last_traded_price_change: float | None
        iv: float | None
        delta: float | None
        gamma: float | None
        theta: float | None
        vega: float | None
        volume: int | None
        open_interest: int | None
        previous_open_interest: int | None
    ```

<a id="page-realtime-data-optionchain-data--response-contract"></a>
## Response Contract

| Field | Type | Meaning |
| --- | --- | --- |
| `asset` | `str` | underlying symbol |
| `expiry` | `str` | selected expiry |
| `at_the_money_strike` | `int` | ATM strike for the current chain state |
| `current_price` | `int` | underlying current price |
| `exchange` | `str` | exchange name |
| `ce` | `list[OptionData]` | call-side option rows |
| `pe` | `list[OptionData]` | put-side option rows |
| `ce[].ref_id` / `pe[].ref_id` | `int` | option instrument identifier |
| `ce[].last_traded_price` / `pe[].last_traded_price` | `int` | option last traded price |
| `ce[].iv` / `pe[].iv` | `float` | implied volatility |
| `ce[].delta` / `pe[].delta` | `float` | delta |
| `ce[].gamma` / `pe[].gamma` | `float` | gamma |
| `ce[].theta` / `pe[].theta` | `float` | theta |
| `ce[].vega` / `pe[].vega` | `float` | vega |
| `ce[].open_interest` / `pe[].open_interest` | `int` | open interest |
| `ce[].volume` / `pe[].volume` | `int` | traded volume |

<a id="page-realtime-data-optionchain-data--implementation-notes"></a>
## Implementation Notes

- This stream is the realtime counterpart to the snapshot [Option Chain](#page-market-data-option-chain) page.
- Subscription keys typically combine the underlying and expiry.
- When building the underlying portion from `get_instruments_dataframe()`, use the `asset` column and pair it with the chosen `expiry`.
- Prices and strikes are returned in exchange-native units where applicable.

!!! important-rules "Important Rules"
    - This is a realtime stream, not a snapshot API.
    - Option Chain subscriptions have high weight cost. Review [Subscription Limits](#page-realtime-data-subscription-limits).
    - Realtime option-chain subscriptions support eligible underlyings from `NSE`, `BSE`, and `MCX`.
    - Use [Get Instruments](#page-get-instruments) to retrieve the latest instrument expiries before building an `ASSET:EXPIRY` option-chain subscription key.
    - Use the correct underlying and expiry key format when subscribing.
    - Do not assume identifiers or contract availability are identical across environments.

<a id="page-realtime-data-optionchain-data--what-to-read-next"></a>
## What To Read Next

1. [Realtime Data](#page-realtime-data-realtime-data)
2. [Subscription Limits](#page-realtime-data-subscription-limits)
3. [Option Chain](#page-market-data-option-chain)

---

Source: docs/python-sdk-v3/realtime-data/orderbook-data.md

<a id="page-realtime-data-orderbook-data"></a>
<a id="page-realtime-data-orderbook-data--order-book-data"></a>
## Order Book Data

The `orderbook` realtime stream delivers continuously updating market-depth data for subscribed instruments.

This stream can be used with supported `ref_id` values resolved from `NSE`, `BSE`, and `MCX`.

!!! note "LLM guidance"
    Use this page when the application needs live market-depth updates keyed by `ref_id`. Use [Market Quotes](#page-market-data-market-quotes) for one-time order-book snapshots instead of a streaming feed.

<a id="page-realtime-data-orderbook-data--basic-usage"></a>
## Basic Usage

```python
from nubra_python_sdk.ticker import websocketdata
from nubra_python_sdk.refdata.instruments import InstrumentData
from nubra_python_sdk.start_sdk import InitNubraSdk, NubraEnv

nubra = InitNubraSdk(NubraEnv.PROD, api_key_login=True)
instruments = InstrumentData(nubra)

nse_ref_id = instruments.get_instrument_by_symbol("HDFCBANK", exchange="NSE").ref_id
bse_ref_id = instruments.get_instrument_by_symbol("HDFCBANK", exchange="BSE").ref_id
mcx_ref_id = instruments.get_instrument_by_symbol("FUT_CRUDEOIL_20260618", exchange="MCX").ref_id

def on_orderbook_data(msg):
    print("[ORDERBOOK]", msg)

def on_connect(msg):
    print("[status]", msg)

def on_close(reason):
    print(f"Closed: {reason}")

def on_error(err):
    print(f"Error: {err}")

socket = websocketdata.NubraDataSocket(
    client=nubra,
    on_orderbook_data=on_orderbook_data,
    on_connect=on_connect,
    on_close=on_close,
    on_error=on_error,
)

socket.connect()
socket.subscribe([str(nse_ref_id)], data_type="orderbook")
socket.subscribe([str(bse_ref_id)], data_type="orderbook")
socket.subscribe([str(mcx_ref_id)], data_type="orderbook")
socket.keep_running()
```

<a id="page-realtime-data-orderbook-data--subscription-contract"></a>
## Subscription Contract

| Parameter | Type | Required | Meaning |
| --- | --- | ---: | --- |
| `ref_ids` | `list[str]` | yes | instrument reference IDs |
| `data_type` | `str` | yes | must be `orderbook` |

<a id="page-realtime-data-orderbook-data--response-shape"></a>
## Response Shape

!!! response-shape "Response Shape"

    ```python
    class OrderBookWrapper:
        ref_id: int
        timestamp: int
        last_traded_price: int
        last_traded_quantity: int
        volume: int
        bids: list[Orders]
        asks: list[Orders]
    
    class Orders:
        price: int
        quantity: int
        num_orders: int
    ```

<a id="page-realtime-data-orderbook-data--response-contract"></a>
## Response Contract

| Field | Type | Meaning |
| --- | --- | --- |
| `ref_id` | `int` | subscribed instrument identifier |
| `timestamp` | `int` | event timestamp |
| `last_traded_price` | `int` | latest traded price |
| `last_traded_quantity` | `int` | latest traded quantity |
| `volume` | `int` | traded volume |
| `bids` | `list[Orders]` | bid-side market depth |
| `asks` | `list[Orders]` | ask-side market depth |
| `bids[].price` / `asks[].price` | `int` | price at that level |
| `bids[].quantity` / `asks[].quantity` | `int` | quantity at that level |
| `bids[].num_orders` / `asks[].num_orders` | `int` | order count at that level |

<a id="page-realtime-data-orderbook-data--implementation-notes"></a>
## Implementation Notes

- This stream is the realtime counterpart to snapshot [Market Quotes](#page-market-data-market-quotes).
- Use `ref_id` values resolved from the matching exchange instruments master.
- Bid and ask prices are returned in exchange-native units where applicable.

!!! important-rules "Important Rules"
    - This is a realtime stream, not a snapshot API.
    - `orderbook` subscriptions require valid `ref_id` values.
    - `orderbook` subscriptions can use eligible instrument `ref_id` values from `NSE`, `BSE`, and `MCX`.
    - Review [Subscription Limits](#page-realtime-data-subscription-limits) before opening large numbers of depth subscriptions.

<a id="page-realtime-data-orderbook-data--what-to-read-next"></a>
## What To Read Next

1. [Realtime Data](#page-realtime-data-realtime-data)
2. [Subscription Limits](#page-realtime-data-subscription-limits)
3. [Market Quotes](#page-market-data-market-quotes)
4. [Get Instruments](#page-get-instruments)

---

Source: docs/python-sdk-v3/realtime-data/greeks-data.md

<a id="page-realtime-data-greeks-data"></a>
<a id="page-realtime-data-greeks-data--greeks-data"></a>
## Greeks Data

The `greeks` realtime stream delivers continuously updating option Greeks and related option fields for a subscribed option contract.

This stream supports eligible option contracts from `NSE`, `BSE`, and `MCX`.

!!! note "LLM guidance"
    Use this page when the application needs live Greeks for one or more option `ref_id` values. Use snapshot option-chain APIs for one-time inspection instead of continuously updating Greeks.

<a id="page-realtime-data-greeks-data--basic-usage"></a>
## Basic Usage

```python
from nubra_python_sdk.ticker import websocketdata
from nubra_python_sdk.marketdata.market_data import MarketData
from nubra_python_sdk.start_sdk import InitNubraSdk, NubraEnv

nubra = InitNubraSdk(NubraEnv.PROD, api_key_login=True)
market_data = MarketData(nubra)

def get_atm_call_ref_id(instrument, exchange):
    chain = market_data.option_chain(instrument, exchange=exchange).chain
    atm_ce = next(
        (opt for opt in chain.ce if opt.strike_price == chain.at_the_money_strike),
        chain.ce[0],
    )
    return str(atm_ce.ref_id)

nse_option_ref_id = get_atm_call_ref_id("NIFTY", "NSE")
bse_option_ref_id = get_atm_call_ref_id("SENSEX", "BSE")
mcx_option_ref_id = get_atm_call_ref_id("CRUDEOIL", "MCX")

def on_greeks_data(msg):
    print("[GREEKS]", msg)

def on_connect(msg):
    print("[status]", msg)

def on_close(reason):
    print(f"Closed: {reason}")

def on_error(err):
    print(f"Error: {err}")

socket = websocketdata.NubraDataSocket(
    client=nubra,
    on_greeks_data=on_greeks_data,
    on_connect=on_connect,
    on_close=on_close,
    on_error=on_error,
)

socket.connect()
socket.subscribe([nse_option_ref_id], data_type="greeks")
socket.subscribe([bse_option_ref_id], data_type="greeks")
socket.subscribe([mcx_option_ref_id], data_type="greeks")
socket.keep_running()
```

<a id="page-realtime-data-greeks-data--subscription-contract"></a>
## Subscription Contract

| Parameter | Type | Required | Meaning |
| --- | --- | ---: | --- |
| `ref_ids` | `list[str]` | yes | option reference IDs |
| `data_type` | `str` | yes | must be `greeks` |

<a id="page-realtime-data-greeks-data--response-shape"></a>
## Response Shape

!!! response-shape "Response Shape"

    ```python
    class OptionData:
        ref_id: int
        timestamp: int
        strike_price: int
        lot_size: int
        last_traded_price: int | None
        last_traded_price_change: float | None
        iv: float | None
        delta: float | None
        gamma: float | None
        theta: float | None
        vega: float | None
        volume: int | None
        open_interest: int | None
        previous_open_interest: int | None
    ```

<a id="page-realtime-data-greeks-data--response-contract"></a>
## Response Contract

| Field | Type | Meaning |
| --- | --- | --- |
| `ref_id` | `int` | option instrument identifier |
| `timestamp` | `int` | event timestamp |
| `strike_price` | `int` | strike price |
| `lot_size` | `int` | lot size |
| `last_traded_price` | `int` | latest traded option price |
| `last_traded_price_change` | `float` | option price change field |
| `iv` | `float` | implied volatility |
| `delta` | `float` | delta |
| `gamma` | `float` | gamma |
| `theta` | `float` | theta |
| `vega` | `float` | vega |
| `volume` | `int` | traded volume |
| `open_interest` | `int` | open interest |
| `previous_open_interest` | `int` | previous open interest |

<a id="page-realtime-data-greeks-data--implementation-notes"></a>
## Implementation Notes

- Subscribe using option `ref_id`, not the underlying symbol.
- Use option `ref_id` values resolved from the matching exchange option-chain snapshot.
- This stream is useful when the application needs continuously updating sensitivity metrics.
- Use the snapshot option-chain page when you only need one-time inspection.

!!! important-rules "Important Rules"
    - This is a realtime stream, not a snapshot API.
    - `greeks` subscriptions require valid option `ref_id` values.
    - Greeks subscriptions support eligible option `ref_id` values from `NSE`, `BSE`, and `MCX`.
    - Use [Get Instruments](#page-get-instruments) to retrieve the latest instrument expiries and resolve the correct option contract before subscribing by `ref_id`.
    - Review [Subscription Limits](#page-realtime-data-subscription-limits) before opening large numbers of subscriptions.

<a id="page-realtime-data-greeks-data--what-to-read-next"></a>
## What To Read Next

1. [Realtime Data](#page-realtime-data-realtime-data)
2. [Subscription Limits](#page-realtime-data-subscription-limits)
3. [Option Chain](#page-market-data-option-chain)
4. [Get Instruments](#page-get-instruments)

---

Source: docs/python-sdk-v3/realtime-data/ohlcv-data.md

<a id="page-realtime-data-ohlcv-data"></a>
<a id="page-realtime-data-ohlcv-data--ohlcv-data"></a>
## OHLCV Data

The `ohlcv` realtime stream delivers continuously updating OHLCV candle buckets for supported symbols at the requested interval.

This stream supports eligible symbols from `NSE`, `BSE`, and `MCX`.

!!! note "LLM guidance"
    Use this page when the application needs the current interval candle updated in realtime. This stream does not return prior interval history. Use [Historical Market Data](#page-market-data-historical-market-data) for retrospective time-window queries.

<a id="page-realtime-data-ohlcv-data--basic-usage"></a>
## Basic Usage

```python
from nubra_python_sdk.ticker import websocketdata
from nubra_python_sdk.start_sdk import InitNubraSdk, NubraEnv

nubra = InitNubraSdk(NubraEnv.PROD, api_key_login=True)

def on_ohlcv_data(msg):
    print("[OHLCV]", msg)

def on_connect(msg):
    print("[status]", msg)

def on_close(reason):
    print(f"Closed: {reason}")

def on_error(err):
    print(f"Error: {err}")

socket = websocketdata.NubraDataSocket(
    client=nubra,
    on_ohlcv_data=on_ohlcv_data,
    on_connect=on_connect,
    on_close=on_close,
    on_error=on_error,
)

socket.connect()
socket.subscribe(["NIFTY", "HDFCBANK"], data_type="ohlcv", interval="10m", exchange="NSE")
socket.subscribe(["SENSEX"], data_type="ohlcv", interval="10m", exchange="BSE")
socket.subscribe(["FUT_CRUDEOIL_20260618"], data_type="ohlcv", interval="10m", exchange="MCX")
socket.keep_running()
```

<a id="page-realtime-data-ohlcv-data--supported-intervals"></a>
## Supported Intervals

- `1m`
- `1s`
- `2s`
- `5s`
- `2m`
- `3m`
- `5m`
- `10m`
- `15m`
- `30m`
- `1h`
- `2h`
- `4h`
- `1d`

<a id="page-realtime-data-ohlcv-data--subscription-contract"></a>
## Subscription Contract

| Parameter | Type | Required | Meaning |
| --- | --- | ---: | --- |
| `symbols` | `list[str]` | yes | supported index or stock symbols |
| `data_type` | `str` | yes | must be `ohlcv` |
| `interval` | `str` | yes | candle interval |
| `exchange` | `str` | no | exchange override such as `NSE`, `BSE`, or `MCX` |

<a id="page-realtime-data-ohlcv-data--response-shape"></a>
## Response Shape

!!! response-shape "Response Shape"

    ```python
    class OhlcvDataWrapper:
        indexname: str
        exchange: str
        interval: str
        timestamp: int
        open: int
        high: int
        low: int
        close: int
        bucket_volume: int
        tick_volume: int
        cumulative_volume: int
        bucket_timestamp: int
    ```

<a id="page-realtime-data-ohlcv-data--response-contract"></a>
## Response Contract

| Field | Type | Meaning |
| --- | --- | --- |
| `indexname` | `str` | subscribed symbol |
| `exchange` | `str` | exchange name |
| `interval` | `str` | candle interval |
| `timestamp` | `int` | candle close timestamp |
| `open` | `int` | candle open |
| `high` | `int` | candle high |
| `low` | `int` | candle low |
| `close` | `int` | candle close |
| `bucket_volume` | `int` | traded volume for the candle bucket |
| `tick_volume` | `int` | tick-level update volume |
| `cumulative_volume` | `int` | session cumulative volume |
| `bucket_timestamp` | `int` | candle start timestamp |

<a id="page-realtime-data-ohlcv-data--implementation-notes"></a>
## Implementation Notes

- Each update represents the stream's candle bucket data, not a one-time historical query.
- The stream provides the current interval candle data in realtime, not a historical series of prior interval buckets.
- Use [Historical Market Data](#page-market-data-historical-market-data) for retrospective time-window queries.
- Price fields are returned in exchange-native units where applicable.

!!! important-rules "Important Rules"
    - This is a realtime stream, not a snapshot API.
    - `interval` must match one of the supported values exactly.
    - OHLCV subscriptions support eligible symbols from `NSE`, `BSE`, and `MCX`.
    - OHLCV streaming gives the current interval candle updates in realtime, not prior days or historical interval series.
    - Use OHLCV streaming for live candle updates and historical data APIs for retrospective windows.
    - Review [Subscription Limits](#page-realtime-data-subscription-limits) before opening large numbers of subscriptions.

<a id="page-realtime-data-ohlcv-data--what-to-read-next"></a>
## What To Read Next

1. [Realtime Data](#page-realtime-data-realtime-data)
2. [Subscription Limits](#page-realtime-data-subscription-limits)
3. [Historical Market Data](#page-market-data-historical-market-data)

---

Source: docs/python-sdk-v3/realtime-data/subscription-limits.md

<a id="page-realtime-data-subscription-limits"></a>
<a id="page-realtime-data-subscription-limits--subscription-limits"></a>
## Subscription Limits

Nubra realtime WebSocket streams use a weight-based subscription model. Each active subscription consumes weight points, and the combined total for a session must remain within the allowed session limit.

<a id="page-realtime-data-subscription-limits--when-to-use-this-page"></a>
## When To Use This Page

Use this page when you need to:

- estimate how many streams a session can hold
- understand why a subscription request may be rejected
- plan WebSocket-heavy dashboards or scanners
- compare stream cost across data types

!!! note "LLM guidance"
    Use this page when generating realtime subscription logic. Subscription capacity is governed by active session weight, not just by request count or symbol count, and the weight is applied per subscribed instrument or subscription key.

<a id="page-realtime-data-subscription-limits--weight-table"></a>
## Weight Table

The weight below applies per subscribed instrument or subscription key.

| Stream | Weight per Subscription |
| --- | ---: |
| Option Chain | `20` |
| Order Book | `5` |
| OHLCV | `2` |
| Index | `1` |
| Greeks | `1` |

<a id="page-realtime-data-subscription-limits--session-limit"></a>
## Session Limit

| Limit Type | Value |
| --- | ---: |
| Total WebSocket Weight per Session | `50,000` |

<a id="page-realtime-data-subscription-limits--quick-examples"></a>
## Quick Examples

```text
300 Option Chain subscriptions -> 300 x 20 = 6,000
400 Order Book subscriptions   -> 400 x 5  = 2,000
1,000 Index subscriptions      -> 1,000 x 1 = 1,000
Total                          -> 9,000 / 50,000
```

```text
1,000 Option Chain subscriptions -> 20,000 / 50,000
```

```text
2,600 Option Chain subscriptions -> 52,000 / 50,000
Not allowed: exceeds the session limit
```

<a id="page-realtime-data-subscription-limits--implementation-notes"></a>
## Implementation Notes

- Weight is enforced per active WebSocket session.
- Weight is charged per subscribed instrument or subscription key.
- Unsubscribing frees session weight.
- Heavier stream types such as option chain consume capacity faster than index or Greeks streams.
- Review [Rate Limits & API Usage](#page-ratelimits) for the broader platform limits picture.

!!! important-rules "Important Rules"
    - Subscription capacity is controlled by total active session weight, not just symbol count.
    - Stream weight is applied per subscribed instrument or subscription key.
    - Requests that exceed the remaining session weight are rejected.
    - Option Chain subscriptions are the heaviest among the documented stream types.
    - Unsubscribe from streams you no longer need to recover weight.
    - Plan session design before opening large numbers of subscriptions.

<a id="page-realtime-data-subscription-limits--need-higher-limits"></a>
## Need Higher Limits?

If your use case needs higher WebSocket capacity, contact:

- **support@nubra.io**

<a id="page-realtime-data-subscription-limits--what-to-read-next"></a>
## What To Read Next

1. [Realtime Data](#page-realtime-data-realtime-data)
2. [Rate Limits & API Usage](#page-ratelimits)

---

Source: docs/python-sdk-v3/trading/orders/orders.md

<a id="page-trading-orders-orders"></a>
<a id="page-trading-orders-orders--trading-overview"></a>
## Trading Overview

<section class="version-hero">
  <div class="version-hero__eyebrow">
    Trading API V3
      </div>
  <p>This is the Python SDK V3 trading guide for SDK <code>0.5.0</code>.</p>
  <p>Use these pages when you want to place and manage orders through the newer V3 payload structure.</p>
</section>

`NubraTrader(nubra)` is the Trading API V3 trading client. Use these pages for Trading API V3 order placement, modification, cancellation, retrieval, and pre-trade funds estimation.

Trading API V3 order workflows are order-ID based. Single orders, independent multi-order items, and strategy orders all return Trading API V3 `intentOrderId` values. For strategy orders, one strategy-level `intentOrderId` represents the full strategy and `legs[]` are details under that order.

!!! note "LLM guidance"
    Use these pages for Trading API V3 intent-order workflows. Generate payload fields such as `refId`, `qty`, `side`, `deliveryType`, `priceType`, `validityType`, `entryPrice`, `entryConfig`, `exitConfig`, `isMultiLeg`, `legs`, and `stratTags`.

<a id="page-trading-orders-orders--basic-usage"></a>
## Basic Usage

```python
from nubra_python_sdk.start_sdk import InitNubraSdk, NubraEnv
from nubra_python_sdk.trading.trading_data import NubraTrader

nubra = InitNubraSdk(NubraEnv.PROD, api_key_login=True)
trader = NubraTrader(nubra)
```

<a id="page-trading-orders-orders--main-methods"></a>
## Main Methods

| Method | Trading API V3 action | Purpose |
| --- | --- | --- |
| `create_order()` | `Trading API V3 create-order request` | create one or more Trading API V3 intent orders |
| `modify_orders_sentinel({...})` | `Trading API V3 modify-order request` | modify one Trading API V3 order or strategy order |
| `modify_orders_sentinel([...])` | `Trading API V3 modify-order request` | modify multiple Trading API V3 orders or strategy orders |
| `cancel_orders_sentinel()` | `Trading API V3 cancel-order request` | cancel full orders or selected exit triggers |
| `orders()` | `Trading API V3 order retrieval` | fetch grouped Trading API V3 orders and strategy order legs |
| `get_order()` | `Trading API V3 order retrieval` | fetch one or more orders directly by `intentOrderId` |
| `get_margin()` | `Trading API V3 funds-required request` | estimate Trading API V3 funds and margin requirement |

<a id="page-trading-orders-orders--page-map"></a>
## Page Map

| Workflow | Page | Use when |
| --- | --- | --- |
| Place one order | [Place Order](#page-trading-orders-place-order) | one single-instrument order with `isMultiLeg: False` |
| Place multiple independent orders | [Place Multiple Orders](#page-trading-orders-place-basket-order) | a list of single-order payloads in one `create_order([...])` call |
| Place one strategy order | [Place Strategy Order](#page-trading-orders-place-flexi-order) | one multi-leg FNO strategy with `isMultiLeg: True` and `legs[]` |
| Modify one order or strategy | [Modify Order](#page-trading-orders-modify-order) | one Trading API V3 `intentOrderId` |
| Modify multiple orders or strategies | [Modify Multi Order](#page-trading-orders-modify-multi-order) | several `orderId` items in one modify request |
| Cancel order or trigger | [Cancel Order](#page-trading-orders-cancel-order) | full cancellation or selected exit trigger cancellation |
| Retrieve orders | [Get Orders](#page-trading-orders-get-order) | single, multi-order, and strategy order snapshots |
| Estimate funds and margin | [Get Margin](#page-trading-orders-get-margin) | pre-trade funds requirement for the same payload shape as placement |

<a id="page-trading-orders-orders--order-id-model"></a>
## Order ID Model

| Order kind | Placement input | Returned ID model |
| --- | --- | --- |
| Single order | one dict with `isMultiLeg: False` | one `intentOrderId` |
| Multi order | list of single-order dicts | one `intentOrderId` per item |
| Strategy order | one dict with `isMultiLeg: True` and `legs[]` | one strategy-level `intentOrderId`; `legs[]` are details |

Use the returned `intentOrderId` for get, modify, cancel, and status-check workflows. Use `get_order(...)` when fetching directly by `intentOrderId`, and use `orders(strat_tags=...)` when fetching by strategy tags. Do not use `basket_id` for Trading API V3 strategy orders.

<a id="page-trading-orders-orders--trading-api-v3-field-groups"></a>
## Trading API V3 Field Groups

| Field group | Fields |
| --- | --- |
| Core single order | `refId`, `qty`, `side`, `deliveryType`, `priceType`, `validityType`, `entryPrice`, `isMultiLeg` |
| Strategy order | `isMultiLeg`, `qty`, `side`, `deliveryType`, `entryPrice`, `legs[].refId`, `legs[].unitQty` |
| Entry conditions | `entryConfig.entryTime`, `entryConfig.triggers.ltp.above.value`, `entryConfig.triggers.ltp.below.value`, `entryConfig.triggers.ltp.atOrAbove.value`, `entryConfig.triggers.ltp.atOrBelow.value` |
| Stop-loss exit | `exitConfig.stoplossParams.stoplossTriggerPrice.value`, `exitConfig.stoplossParams.stoplossLimitPrice.value`, `exitConfig.stoplossParams.stoplossTrailJump` |
| Target exit | `exitConfig.targetParams.targetProfitTriggerPrice.value`, `exitConfig.targetParams.targetProfitLimitPrice.value` |
| Timed exit | `exitConfig.exitTime` |
| Iceberg | `icebergInfo.numberOfLegs` or `icebergInfo.maxQtyPerLeg` |
| Metadata | `algoId`, `stratTags`, `goodTillDate`, `executionMode` |

<a id="page-trading-orders-orders--trading-api-v3-enum-values"></a>
## Trading API V3 Enum Values

| Field | Values |
| --- | --- |
| `side` | `BUY`, `SELL` |
| `deliveryType` | `IDAY`, `CNC` |
| `priceType` | `LIMIT`, `MARKET` |
| `validityType` | `DAY`, `IOC`, `GTE` |
| `executionMode` | `ENTRY`, `EXIT`, `ENTRY_AND_EXIT` |
| `entryConfig.triggers.ltp` | `above`, `below`, `atOrAbove`, `atOrBelow` |
| `exitTriggerKind` | `STOPLOSS`, `TARGET_PROFIT`, `TRAILING_STOP` |
| `orders(status=...)` | `OPEN`, `EXECUTED`, `REJECTED`, `GTE`, `CANCELLED`, `EXPIRED` |
| `orders(exchange=...)` | `NSE`, `BSE`, `MCX` |

<a id="page-trading-orders-orders--important-rules"></a>
## Important Rules

!!! important-rules "Important Rules"
    - Initialize `NubraTrader(nubra)` for Trading API V3 order workflows.
    - Trading API V3 methods require the account-side Sentinel/OMS flag to be enabled.
    - `create_order()` accepts a single dict, a list of dicts, or a dict with an `orders` key in the V3 flow.
    - Resolve environment-correct `refId` values before sending trading or margin requests.
    - Use the documented Trading API V3 field names in placement, modify, cancel, get-margin, and response examples.
    - Prices are typically passed in exchange-native integer units such as paise for NSE instruments.
    - `MARKET` orders are supported. In the current SDK flow, pair `priceType: "MARKET"` with `validityType: "IOC"` and omit the limit entry price.
    - Single-leg orders require `refId`, `qty`, `side`, `deliveryType`, `isMultiLeg: False`, and `executionMode`.
    - Strategy orders require `isMultiLeg: True`, a non-empty `legs` list, signed `unitQty`, and a strategy-level `side`.
    - Modify and cancel strategy orders by the strategy-level `intentOrderId`; do not resend `legs`.
    - Use `orders()` for all Trading API V3 order retrieval, including strategy order leg inspection.
    - In V3, `live`, `executed`, and `tag` parameters are ignored by `orders()`.
    - Use `get_margin()` before placement when funds requirement matters.
    - Review [Rate Limits & API Usage](#page-ratelimits) before building high-throughput trading logic.

<a id="page-trading-orders-orders--what-to-read-next"></a>
## What To Read Next

1. [Place Order](#page-trading-orders-place-order)
2. [Place Strategy Order](#page-trading-orders-place-flexi-order)
3. [Get Orders](#page-trading-orders-get-order)
4. [Get Margin](#page-trading-orders-get-margin)

---

Source: docs/python-sdk-v3/trading/orders/place-order.md

<a id="page-trading-orders-place-order"></a>
<a id="page-trading-orders-place-order--place-single-order"></a>
## Place Single Order

`create_order()` places one Trading API V3 order using `NubraTrader(nubra)` and the input is a single order dictionary.

Nubra Trading API place-order functions give users smart, easy-to-use order workflows based on their development needs. Triggers can be price based, time based, or both. Smart order types such as GTE and AMO are also available.

Trigger and iceberg order families help users add multiple conditions for how orders should be placed. The documentation and example code for each supported single-order pattern is below.

!!! note "LLM guidance"
    Use this page only for one independent single-instrument order. A single order has `refId`, `qty`, `side`, `deliveryType`, `isMultiLeg: False`, and `executionMode: "ENTRY"`; it does not set `isMultiLeg=True` and does not send `legs`. For several independent single orders in one request, use [Place Multiple Orders](#page-trading-orders-place-basket-order). For one FNO strategy order made from legs, use [Place Strategy Order](#page-trading-orders-place-flexi-order).

All examples on this page assume the SDK client is initialized for the target environment. The account-side Sentinel/OMS flag must also be enabled before V3 trading requests will execute.

When a payload uses derived prices such as `ltp + 5` or `ltp - 30`, round those values to the instrument's `tick_size` before sending the request. Otherwise the exchange may reject the order with `The entered price is not a multiple of the tick size`.

<a id="page-trading-orders-place-order--basic-usage"></a>
## Basic Usage

```python
from nubra_python_sdk.start_sdk import InitNubraSdk, NubraEnv
from nubra_python_sdk.refdata.instruments import InstrumentData
from nubra_python_sdk.marketdata.market_data import MarketData
from nubra_python_sdk.trading.trading_data import NubraTrader
from nubra_python_sdk.trading.trading_enum import ExchangeEnum

nubra = InitNubraSdk(NubraEnv.PROD, api_key_login=True)

instruments = InstrumentData(nubra)
market_data = MarketData(nubra)
trader = NubraTrader(nubra)

ref_id = instruments.get_instrument_by_symbol("ICICIBANK", exchange=ExchangeEnum.NSE).ref_id
ltp = market_data.quote(ref_id=ref_id, levels=1).orderBook.last_traded_price

result = trader.create_order({
    "refId": ref_id,
    "qty": 1,
    "side": "BUY",
    "deliveryType": "IDAY",
    "priceType": "LIMIT",
    "validityType": "DAY",
    "isMultiLeg": False,
    "executionMode": "ENTRY",
    "entryPrice": ltp,
    "stratTags": ["python-sdk-v3-basic-usage"],  # Use one tag only. Use hyphens only; no underscores, spaces, colons, plus signs, timestamps, or other special characters.
})

print(result)
```

<a id="page-trading-orders-place-order--example-order-patterns"></a>
## Example Order Patterns

These are the main single-order families available in Trading API V3. Each family can be configured further using the detailed sections below.

- market order
- limit order
- AMO order
- trigger or stop-loss order (price based entry/exit)
- iceberg order
- good-till order
- timed entry or exit order (time based entry/exit)

=== "Market Order"

    ```python
    from nubra_python_sdk.start_sdk import InitNubraSdk, NubraEnv
    from nubra_python_sdk.trading.trading_data import NubraTrader
    from nubra_python_sdk.trading.trading_enum import ExchangeEnum
    from nubra_python_sdk.refdata.instruments import InstrumentData

    nubra = InitNubraSdk(NubraEnv.PROD, api_key_login=True)
    instruments = InstrumentData(nubra)
    trade = NubraTrader(nubra)

    ref_id = instruments.get_instrument_by_symbol("ICICIBANK", exchange=ExchangeEnum.NSE).ref_id

    result = trade.create_order({
        "refId": ref_id,
        "qty": 1,
        "side": "BUY",
        "deliveryType": "IDAY",
        "priceType": "MARKET",
        "validityType": "IOC",
        "isMultiLeg": False,
        "executionMode": "ENTRY",
        "stratTags": ["python-sdk-v3-single-market"],  # Use one tag only. Use hyphens only; no underscores, spaces, colons, plus signs, timestamps, or other special characters.
    })

    print(result)
    ```

    Use this pattern when the order should execute as a market order. In the current SDK, `MARKET` orders should use `validityType: "IOC"` and should not send `entryPrice`.

=== "Limit Order"

    ```python
    from nubra_python_sdk.start_sdk import InitNubraSdk, NubraEnv
    from nubra_python_sdk.marketdata.market_data import MarketData
    from nubra_python_sdk.trading.trading_data import NubraTrader
    from nubra_python_sdk.trading.trading_enum import ExchangeEnum
    from nubra_python_sdk.refdata.instruments import InstrumentData

    nubra = InitNubraSdk(NubraEnv.PROD, api_key_login=True)
    instruments = InstrumentData(nubra)
    md = MarketData(nubra)
    trade = NubraTrader(nubra)

    instrument = instruments.get_instrument_by_symbol("ICICIBANK", exchange=ExchangeEnum.NSE)
    ref_id = instrument.ref_id
    tick_size = float(instrument.tick_size)

    def to_tick(price: float) -> float:
        return round(round(price / tick_size) * tick_size, 8)

    quote = md.quote(ref_id=ref_id, levels=5)
    ltp = quote.orderBook.last_traded_price

    result = trade.create_order({
        "refId": ref_id,
        "qty": 1,
        "side": "BUY",
        "deliveryType": "IDAY",
        "priceType": "LIMIT",
        "validityType": "DAY",
        "isMultiLeg": False,
        "executionMode": "ENTRY",
        "entryPrice": to_tick(ltp),
        "stratTags": ["python-sdk-v3-single-limit"],  # Use one tag only. Use hyphens only; no underscores, spaces, colons, plus signs, timestamps, or other special characters.
    })

    print(result)
    ```

    Use this pattern when you want to place a standard single-instrument limit order.

=== "AMO Order"

    ```python
    from nubra_python_sdk.start_sdk import InitNubraSdk, NubraEnv
    from nubra_python_sdk.marketdata.market_data import MarketData
    from nubra_python_sdk.trading.trading_data import NubraTrader
    from nubra_python_sdk.trading.trading_enum import ExchangeEnum
    from nubra_python_sdk.refdata.instruments import InstrumentData

    nubra = InitNubraSdk(NubraEnv.PROD, api_key_login=True)
    instruments = InstrumentData(nubra)
    md = MarketData(nubra)
    trade = NubraTrader(nubra)

    instrument = instruments.get_instrument_by_symbol("ICICIBANK", exchange=ExchangeEnum.NSE)
    ref_id = instrument.ref_id
    tick_size = float(instrument.tick_size)

    def to_tick(price: float) -> float:
        return round(round(price / tick_size) * tick_size, 8)

    quote = md.quote(ref_id=ref_id, levels=5)
    ltp = quote.orderBook.last_traded_price

    result = trade.create_order({
        "refId": ref_id,
        "qty": 1,
        "side": "BUY",
        "deliveryType": "IDAY",
        "priceType": "LIMIT",
        "validityType": "DAY",
        "isMultiLeg": False,
        "executionMode": "ENTRY",
        "entryPrice": to_tick(ltp),
        "stratTags": ["python-sdk-v3-amo-limit"],  # Use one tag only. Use hyphens only; no underscores, spaces, colons, plus signs, timestamps, or other special characters.
    })

    print(result)
    ```

    Use this pattern for a standard limit order placed after market hours. Trading API V3 treats eligible after-market submissions as AMO; there is no separate AMO payload field in this request.

=== "Trigger / Stoploss"

    ```python
    from nubra_python_sdk.start_sdk import InitNubraSdk, NubraEnv
    from nubra_python_sdk.marketdata.market_data import MarketData
    from nubra_python_sdk.trading.trading_data import NubraTrader
    from nubra_python_sdk.trading.trading_enum import ExchangeEnum
    from nubra_python_sdk.refdata.instruments import InstrumentData

    nubra = InitNubraSdk(NubraEnv.PROD, api_key_login=True)
    instruments = InstrumentData(nubra)
    md = MarketData(nubra)
    trade = NubraTrader(nubra)

    instrument = instruments.get_instrument_by_symbol("ICICIBANK", exchange=ExchangeEnum.NSE)
    ref_id = instrument.ref_id
    tick_size = float(instrument.tick_size)

    def to_tick(price: float) -> float:
        return round(round(price / tick_size) * tick_size, 8)

    quote = md.quote(ref_id=ref_id, levels=5)
    ltp = quote.orderBook.last_traded_price

    result = trade.create_order({
        "refId": ref_id,
        "qty": 1,
        "side": "BUY",
        "deliveryType": "IDAY",
        "priceType": "LIMIT",
        "validityType": "DAY",
        "isMultiLeg": False,
        "executionMode": "ENTRY_AND_EXIT",
        "entryPrice": to_tick(ltp + 5),
        "entryConfig": {
            "triggers": {
                "ltp": {
                    "atOrAbove": {"value": to_tick(ltp + 5)}
                }
            }
        },
        "exitConfig": {
            "stoplossParams": {
                "stoplossTriggerPrice": {"value": to_tick(ltp - 20)},
                "stoplossLimitPrice": {"value": to_tick(ltp - 30)}
            }
        },
        "stratTags": ["python-sdk-v3-trigger-stoploss"],  # Use one tag only. Use hyphens only; no underscores, spaces, colons, plus signs, timestamps, or other special characters.
    })

    print(result)
    ```

    Use this family when the entry is trigger-based, when the order carries a stop-loss exit, or when both are required.
    For post-placement edits, continue with [Modify Order](#page-trading-orders-modify-order).

=== "Iceberg Order"

    ```python
    from nubra_python_sdk.start_sdk import InitNubraSdk, NubraEnv
    from nubra_python_sdk.marketdata.market_data import MarketData
    from nubra_python_sdk.trading.trading_data import NubraTrader
    from nubra_python_sdk.trading.trading_enum import ExchangeEnum
    from nubra_python_sdk.refdata.instruments import InstrumentData

    nubra = InitNubraSdk(NubraEnv.PROD, api_key_login=True)
    instruments = InstrumentData(nubra)
    md = MarketData(nubra)
    trade = NubraTrader(nubra)

    instrument = instruments.get_instrument_by_symbol("ICICIBANK", exchange=ExchangeEnum.NSE)
    ref_id = instrument.ref_id
    tick_size = float(instrument.tick_size)

    def to_tick(price: float) -> float:
        return round(round(price / tick_size) * tick_size, 8)

    quote = md.quote(ref_id=ref_id, levels=5)
    ltp = quote.orderBook.last_traded_price

    result = trade.create_order({
        "refId": ref_id,
        "qty": 1000,
        "side": "BUY",
        "deliveryType": "IDAY",
        "priceType": "LIMIT",
        "validityType": "DAY",
        "isMultiLeg": False,
        "executionMode": "ENTRY",
        "entryPrice": ltp,
        "icebergInfo": {
            "maxQtyPerLeg": 100
        },
        "stratTags": ["python-sdk-v3-iceberg"],  # Use one tag only. Use hyphens only; no underscores, spaces, colons, plus signs, timestamps, or other special characters.
    })

    print(result)
    ```

    Use this family when the order quantity should be sliced using `icebergInfo`.

=== "GTE Order"

    ```python
    from nubra_python_sdk.start_sdk import InitNubraSdk, NubraEnv
    from nubra_python_sdk.marketdata.market_data import MarketData
    from nubra_python_sdk.trading.trading_data import NubraTrader
    from nubra_python_sdk.trading.trading_enum import ExchangeEnum
    from nubra_python_sdk.refdata.instruments import InstrumentData

    nubra = InitNubraSdk(NubraEnv.PROD, api_key_login=True)
    instruments = InstrumentData(nubra)
    md = MarketData(nubra)
    trade = NubraTrader(nubra)

    instrument = instruments.get_instrument_by_symbol("ICICIBANK", exchange=ExchangeEnum.NSE)
    ref_id = instrument.ref_id
    tick_size = float(instrument.tick_size)

    def to_tick(price: float) -> float:
        return round(round(price / tick_size) * tick_size, 8)

    quote = md.quote(ref_id=ref_id, levels=5)
    ltp = quote.orderBook.last_traded_price

    result = trade.create_order({
        "refId": ref_id,
        "qty": 1,
        "side": "BUY",
        "deliveryType": "CNC",
        "priceType": "LIMIT",
        "validityType": "GTE",
        "isMultiLeg": False,
        "executionMode": "ENTRY",
        "goodTillDate": "2026-10-31T15:10:00.000Z",
        "entryPrice": to_tick(ltp),
        "stratTags": ["python-sdk-v3-gte"],  # Use one tag only. Use hyphens only; no underscores, spaces, colons, plus signs, timestamps, or other special characters.
    })

    print(result)
    ```

    Use this family when the order should remain valid until the supplied `goodTillDate`.
    For this validated flow, future-dated `GTE` should be paired with `deliveryType: "CNC"`.

=== "Timed Entry / Exit"

    ```python
    from nubra_python_sdk.start_sdk import InitNubraSdk, NubraEnv
    from nubra_python_sdk.marketdata.market_data import MarketData
    from nubra_python_sdk.trading.trading_data import NubraTrader
    from nubra_python_sdk.trading.trading_enum import ExchangeEnum
    from nubra_python_sdk.refdata.instruments import InstrumentData

    nubra = InitNubraSdk(NubraEnv.PROD, api_key_login=True)
    instruments = InstrumentData(nubra)
    md = MarketData(nubra)
    trade = NubraTrader(nubra)

    instrument = instruments.get_instrument_by_symbol("ICICIBANK", exchange=ExchangeEnum.NSE)
    ref_id = instrument.ref_id
    tick_size = float(instrument.tick_size)

    def to_tick(price: float) -> float:
        return round(round(price / tick_size) * tick_size, 8)

    quote = md.quote(ref_id=ref_id, levels=5)
    ltp = quote.orderBook.last_traded_price

    result = trade.create_order({
        "refId": ref_id,
        "qty": 1,
        "side": "BUY",
        "deliveryType": "IDAY",
        "priceType": "LIMIT",
        "validityType": "DAY",
        "isMultiLeg": False,
        "executionMode": "ENTRY_AND_EXIT",
        "entryPrice": to_tick(ltp),
        "entryConfig": {
            "entryTime": "2026-06-17T09:20:00.000Z"
        },
        "exitConfig": {
            "exitTime": "2026-06-17T09:21:00.000Z"
        },
        "stratTags": ["python-sdk-v3-timed-entry-exit"],  # Use one tag only. Use hyphens only; no underscores, spaces, colons, plus signs, timestamps, or other special characters.
    })

    print(result)
    ```

    Use this family when the entry should activate at a specific time, the order should exit at a specific time, or both.
    Replace the sample `entryTime` and `exitTime` values before running the code. They are illustrative placeholders and should be updated to valid times for your current trading session.

<a id="page-trading-orders-place-order--iceberg-orders"></a>
## Iceberg Orders

Use `icebergInfo` when a larger order should be split into smaller visible slices. Choose either `maxQtyPerLeg` or `numberOfLegs`; do not send both in the same order.

=== "Max Qty Per Leg"

    ```python
    from nubra_python_sdk.start_sdk import InitNubraSdk, NubraEnv
    from nubra_python_sdk.marketdata.market_data import MarketData
    from nubra_python_sdk.trading.trading_data import NubraTrader
    from nubra_python_sdk.trading.trading_enum import ExchangeEnum
    from nubra_python_sdk.refdata.instruments import InstrumentData

    nubra = InitNubraSdk(NubraEnv.PROD, api_key_login=True)
    instruments = InstrumentData(nubra)
    md = MarketData(nubra)
    trade = NubraTrader(nubra)

    instrument = instruments.get_instrument_by_symbol("ICICIBANK", exchange=ExchangeEnum.NSE)
    ref_id = instrument.ref_id
    tick_size = float(instrument.tick_size)

    def to_tick(price: float) -> float:
        return round(round(price / tick_size) * tick_size, 8)

    quote = md.quote(ref_id=ref_id, levels=5)
    ltp = quote.orderBook.last_traded_price

    result = trade.create_order({
        "refId": ref_id,
        "qty": 1000,
        "side": "BUY",
        "deliveryType": "IDAY",
        "priceType": "LIMIT",
        "validityType": "DAY",
        "isMultiLeg": False,
        "executionMode": "ENTRY",
        "entryPrice": ltp,
        "icebergInfo": {
            "maxQtyPerLeg": 100
        },
        "stratTags": ["python-sdk-v3-iceberg-max-qty"],  # Use one tag only. Use hyphens only; no underscores, spaces, colons, plus signs, timestamps, or other special characters.
    })

    print(result)
    ```

    Use this pattern when you want each visible iceberg slice to be capped at a fixed quantity.

=== "Number Of Legs"

    ```python
    from nubra_python_sdk.start_sdk import InitNubraSdk, NubraEnv
    from nubra_python_sdk.marketdata.market_data import MarketData
    from nubra_python_sdk.trading.trading_data import NubraTrader
    from nubra_python_sdk.trading.trading_enum import ExchangeEnum
    from nubra_python_sdk.refdata.instruments import InstrumentData

    nubra = InitNubraSdk(NubraEnv.PROD, api_key_login=True)
    instruments = InstrumentData(nubra)
    md = MarketData(nubra)
    trade = NubraTrader(nubra)

    instrument = instruments.get_instrument_by_symbol("ICICIBANK", exchange=ExchangeEnum.NSE)
    ref_id = instrument.ref_id
    tick_size = float(instrument.tick_size)

    def to_tick(price: float) -> float:
        return round(round(price / tick_size) * tick_size, 8)

    quote = md.quote(ref_id=ref_id, levels=5)
    ltp = quote.orderBook.last_traded_price

    result = trade.create_order({
        "refId": ref_id,
        "qty": 1000,
        "side": "BUY",
        "deliveryType": "IDAY",
        "priceType": "LIMIT",
        "validityType": "DAY",
        "isMultiLeg": False,
        "executionMode": "ENTRY",
        "entryPrice": ltp,
        "icebergInfo": {
            "numberOfLegs": 10
        },
        "stratTags": ["python-sdk-v3-iceberg-leg-count"],  # Use one tag only. Use hyphens only; no underscores, spaces, colons, plus signs, timestamps, or other special characters.
    })

    print(result)
    ```

    Use this pattern when you want Trading API V3 to split the total quantity across a fixed number of iceberg slices.

<a id="page-trading-orders-place-order--trigger-order-patterns"></a>
## Trigger Order Patterns

These examples map directly to trigger-based single-order workflows:

- trailing stop-loss exit
- trigger entry above the current price
- trigger entry below the current price
- trigger entry with stop-loss exit
- target-only exit
- stop-loss and target exit

For direct SELL orders, `stoplossLimitPrice.value` must be less than or equal to `stoplossTriggerPrice.value`. For BUY orders with attached exit legs, Trading API V3 still validates the generated stop-loss exit like a SELL order, so keep `stoplossLimitPrice.value` less than or equal to `stoplossTriggerPrice.value` there as well. Trading API V3 rejects payloads where the stop-loss limit is on the wrong side of the stop-loss trigger for the resulting exit side.

=== "Trailing Stoploss"

    ```python
    from nubra_python_sdk.start_sdk import InitNubraSdk, NubraEnv
    from nubra_python_sdk.marketdata.market_data import MarketData
    from nubra_python_sdk.trading.trading_data import NubraTrader
    from nubra_python_sdk.trading.trading_enum import ExchangeEnum
    from nubra_python_sdk.refdata.instruments import InstrumentData

    nubra = InitNubraSdk(NubraEnv.PROD, api_key_login=True)
    instruments = InstrumentData(nubra)
    md = MarketData(nubra)
    trade = NubraTrader(nubra)

    instrument = instruments.get_instrument_by_symbol("ICICIBANK", exchange=ExchangeEnum.NSE)
    ref_id = instrument.ref_id
    tick_size = float(instrument.tick_size)

    def to_tick(price: float) -> float:
        return round(round(price / tick_size) * tick_size, 8)

    quote = md.quote(ref_id=ref_id, levels=5)
    ltp = quote.orderBook.last_traded_price

    result = trade.create_order({
        "refId": ref_id,
        "qty": 1,
        "side": "BUY",
        "deliveryType": "IDAY",
        "priceType": "LIMIT",
        "validityType": "DAY",
        "isMultiLeg": False,
        "executionMode": "ENTRY_AND_EXIT",
        "entryPrice": to_tick(ltp),
        "exitConfig": {
            "stoplossParams": {
                "stoplossTriggerPrice": {"value": to_tick(ltp - 20)},
                "stoplossLimitPrice": {"value": to_tick(ltp - 30)},
                "stoplossTrailJump": 10
            }
        },
        "stratTags": ["python-sdk-v3-trailing-stoploss"],  # Use one tag only. Use hyphens only; no underscores, spaces, colons, plus signs, timestamps, or other special characters.
    })

    print(result)
    ```

    Use this pattern when the order should carry a stop-loss that trails after placement.

=== "Trigger Above"

    ```python
    from nubra_python_sdk.start_sdk import InitNubraSdk, NubraEnv
    from nubra_python_sdk.marketdata.market_data import MarketData
    from nubra_python_sdk.trading.trading_data import NubraTrader
    from nubra_python_sdk.trading.trading_enum import ExchangeEnum
    from nubra_python_sdk.refdata.instruments import InstrumentData

    nubra = InitNubraSdk(NubraEnv.PROD, api_key_login=True)
    instruments = InstrumentData(nubra)
    md = MarketData(nubra)
    trade = NubraTrader(nubra)

    instrument = instruments.get_instrument_by_symbol("ICICIBANK", exchange=ExchangeEnum.NSE)
    ref_id = instrument.ref_id
    tick_size = float(instrument.tick_size)

    def to_tick(price: float) -> float:
        return round(round(price / tick_size) * tick_size, 8)

    quote = md.quote(ref_id=ref_id, levels=5)
    ltp = quote.orderBook.last_traded_price

    result = trade.create_order({
        "refId": ref_id,
        "qty": 1,
        "side": "BUY",
        "deliveryType": "IDAY",
        "priceType": "LIMIT",
        "validityType": "DAY",
        "isMultiLeg": False,
        "executionMode": "ENTRY",
        "entryPrice": to_tick(ltp + 5),
        "entryConfig": {
            "triggers": {
                "ltp": {
                    "atOrAbove": {"value": to_tick(ltp + 5)}
                }
            }
        },
        "stratTags": ["python-sdk-v3-trigger-above"],  # Use one tag only. Use hyphens only; no underscores, spaces, colons, plus signs, timestamps, or other special characters.
    })

    print(result)
    ```

    Use this pattern when the entry should become active only after LTP reaches or crosses the trigger price.

=== "Trigger Below"

    ```python
    from nubra_python_sdk.start_sdk import InitNubraSdk, NubraEnv
    from nubra_python_sdk.marketdata.market_data import MarketData
    from nubra_python_sdk.trading.trading_data import NubraTrader
    from nubra_python_sdk.trading.trading_enum import ExchangeEnum
    from nubra_python_sdk.refdata.instruments import InstrumentData

    nubra = InitNubraSdk(NubraEnv.PROD, api_key_login=True)
    instruments = InstrumentData(nubra)
    md = MarketData(nubra)
    trade = NubraTrader(nubra)

    instrument = instruments.get_instrument_by_symbol("ICICIBANK", exchange=ExchangeEnum.NSE)
    ref_id = instrument.ref_id
    tick_size = float(instrument.tick_size)

    def to_tick(price: float) -> float:
        return round(round(price / tick_size) * tick_size, 8)

    quote = md.quote(ref_id=ref_id, levels=5)
    ltp = quote.orderBook.last_traded_price

    result = trade.create_order({
        "refId": ref_id,
        "qty": 1,
        "side": "BUY",
        "deliveryType": "IDAY",
        "priceType": "LIMIT",
        "validityType": "DAY",
        "isMultiLeg": False,
        "executionMode": "ENTRY",
        "entryPrice": to_tick(ltp - 5),
        "entryConfig": {
            "triggers": {
                "ltp": {
                    "atOrBelow": {"value": to_tick(ltp - 5)}
                }
            }
        },
        "stratTags": ["python-sdk-v3-trigger-below"],  # Use one tag only. Use hyphens only; no underscores, spaces, colons, plus signs, timestamps, or other special characters.
    })

    print(result)
    ```

    Use this pattern when the entry should become active only after LTP falls to or below the trigger price.

=== "Trigger With Stoploss"

    ```python
    from nubra_python_sdk.start_sdk import InitNubraSdk, NubraEnv
    from nubra_python_sdk.marketdata.market_data import MarketData
    from nubra_python_sdk.trading.trading_data import NubraTrader
    from nubra_python_sdk.trading.trading_enum import ExchangeEnum
    from nubra_python_sdk.refdata.instruments import InstrumentData

    nubra = InitNubraSdk(NubraEnv.PROD, api_key_login=True)
    instruments = InstrumentData(nubra)
    md = MarketData(nubra)
    trade = NubraTrader(nubra)

    instrument = instruments.get_instrument_by_symbol("ICICIBANK", exchange=ExchangeEnum.NSE)
    ref_id = instrument.ref_id
    tick_size = float(instrument.tick_size)

    def to_tick(price: float) -> float:
        return round(round(price / tick_size) * tick_size, 8)

    quote = md.quote(ref_id=ref_id, levels=5)
    ltp = quote.orderBook.last_traded_price

    result = trade.create_order({
        "refId": ref_id,
        "qty": 1,
        "side": "BUY",
        "deliveryType": "IDAY",
        "priceType": "LIMIT",
        "validityType": "DAY",
        "isMultiLeg": False,
        "executionMode": "ENTRY_AND_EXIT",
        "entryPrice": to_tick(ltp + 5),
        "entryConfig": {
            "triggers": {
                "ltp": {
                    "atOrAbove": {"value": to_tick(ltp + 5)}
                }
            }
        },
        "exitConfig": {
            "stoplossParams": {
                "stoplossTriggerPrice": {"value": to_tick(ltp - 20)},
                "stoplossLimitPrice": {"value": to_tick(ltp - 30)}
            }
        },
        "stratTags": ["python-sdk-v3-trigger-stoploss"],  # Use one tag only. Use hyphens only; no underscores, spaces, colons, plus signs, timestamps, or other special characters.
    })

    print(result)
    ```

    Use this pattern when the entry is trigger-based and the created order should also carry a stop-loss exit.

=== "Target Only"

    ```python
    from nubra_python_sdk.start_sdk import InitNubraSdk, NubraEnv
    from nubra_python_sdk.marketdata.market_data import MarketData
    from nubra_python_sdk.trading.trading_data import NubraTrader
    from nubra_python_sdk.trading.trading_enum import ExchangeEnum
    from nubra_python_sdk.refdata.instruments import InstrumentData

    nubra = InitNubraSdk(NubraEnv.PROD, api_key_login=True)
    instruments = InstrumentData(nubra)
    md = MarketData(nubra)
    trade = NubraTrader(nubra)

    instrument = instruments.get_instrument_by_symbol("ICICIBANK", exchange=ExchangeEnum.NSE)
    ref_id = instrument.ref_id
    tick_size = float(instrument.tick_size)

    def to_tick(price: float) -> float:
        return round(round(price / tick_size) * tick_size, 8)

    quote = md.quote(ref_id=ref_id, levels=5)
    ltp = quote.orderBook.last_traded_price

    result = trade.create_order({
        "refId": ref_id,
        "qty": 1,
        "side": "BUY",
        "deliveryType": "IDAY",
        "priceType": "LIMIT",
        "validityType": "DAY",
        "isMultiLeg": False,
        "executionMode": "ENTRY_AND_EXIT",
        "entryPrice": ltp,
        "exitConfig": {
            "targetParams": {
                "targetProfitTriggerPrice": {"value": to_tick(ltp + 40)},
                "targetProfitLimitPrice": {"value": to_tick(ltp + 30)}
            }
        },
        "stratTags": ["python-sdk-v3-target-only"],  # Use one tag only. Use hyphens only; no underscores, spaces, colons, plus signs, timestamps, or other special characters.
    })

    print(result)
    ```

    Use this pattern when the order should carry a target-profit exit without a stop-loss exit.

=== "Stoploss + Target"

    ```python
    from nubra_python_sdk.start_sdk import InitNubraSdk, NubraEnv
    from nubra_python_sdk.marketdata.market_data import MarketData
    from nubra_python_sdk.trading.trading_data import NubraTrader
    from nubra_python_sdk.trading.trading_enum import ExchangeEnum
    from nubra_python_sdk.refdata.instruments import InstrumentData

    nubra = InitNubraSdk(NubraEnv.PROD, api_key_login=True)
    instruments = InstrumentData(nubra)
    md = MarketData(nubra)
    trade = NubraTrader(nubra)

    instrument = instruments.get_instrument_by_symbol("ICICIBANK", exchange=ExchangeEnum.NSE)
    ref_id = instrument.ref_id
    tick_size = float(instrument.tick_size)

    def to_tick(price: float) -> float:
        return round(round(price / tick_size) * tick_size, 8)

    quote = md.quote(ref_id=ref_id, levels=5)
    ltp = quote.orderBook.last_traded_price

    result = trade.create_order({
        "refId": ref_id,
        "qty": 1,
        "side": "BUY",
        "deliveryType": "IDAY",
        "priceType": "LIMIT",
        "validityType": "DAY",
        "isMultiLeg": False,
        "executionMode": "ENTRY_AND_EXIT",
        "entryPrice": to_tick(ltp),
        "exitConfig": {
            "stoplossParams": {
                "stoplossTriggerPrice": {"value": to_tick(ltp - 20)},
                "stoplossLimitPrice": {"value": to_tick(ltp - 30)}
            },
            "targetParams": {
                "targetProfitTriggerPrice": {"value": to_tick(ltp + 40)},
                "targetProfitLimitPrice": {"value": to_tick(ltp + 30)}
            }
        },
        "stratTags": ["python-sdk-v3-stoploss-target"],  # Use one tag only. Use hyphens only; no underscores, spaces, colons, plus signs, timestamps, or other special characters.
    })

    print(result)
    ```

    Use this pattern when the order should carry both stop-loss and target-profit exit triggers.

<a id="page-trading-orders-place-order--timed-entry-exit-patterns"></a>
## Timed Entry / Exit Patterns

These examples map directly to time-based single-order workflows:

- timed entry
- timed exit
- timed entry with timed exit

When both `entryConfig.entryTime` and `exitConfig.exitTime` are sent, `exitTime` must be at least 30 seconds after `entryTime`. Timed exits must also be inside the allowed Trading API V3 market-session window.
Replace the sample timestamps in these snippets before running them. Use times that are valid for the trading session in which you are testing.

=== "Timed Entry"

    ```python
    from nubra_python_sdk.start_sdk import InitNubraSdk, NubraEnv
    from nubra_python_sdk.marketdata.market_data import MarketData
    from nubra_python_sdk.trading.trading_data import NubraTrader
    from nubra_python_sdk.trading.trading_enum import ExchangeEnum
    from nubra_python_sdk.refdata.instruments import InstrumentData

    nubra = InitNubraSdk(NubraEnv.PROD, api_key_login=True)
    instruments = InstrumentData(nubra)
    md = MarketData(nubra)
    trade = NubraTrader(nubra)

    instrument = instruments.get_instrument_by_symbol("ICICIBANK", exchange=ExchangeEnum.NSE)
    ref_id = instrument.ref_id
    tick_size = float(instrument.tick_size)

    def to_tick(price: float) -> float:
        return round(round(price / tick_size) * tick_size, 8)

    quote = md.quote(ref_id=ref_id, levels=5)
    ltp = quote.orderBook.last_traded_price

    result = trade.create_order({
        "refId": ref_id,
        "qty": 1,
        "side": "BUY",
        "deliveryType": "IDAY",
        "priceType": "LIMIT",
        "validityType": "DAY",
        "isMultiLeg": False,
        "executionMode": "ENTRY",
        "entryPrice": to_tick(ltp),
        "entryConfig": {
            "entryTime": "2026-06-17T09:20:00.000Z"
        },
        "stratTags": ["python-sdk-v3-timed-entry"],  # Use one tag only. Use hyphens only; no underscores, spaces, colons, plus signs, timestamps, or other special characters.
    })

    print(result)
    ```

    Use this pattern when the order entry should become active at a specific time.

=== "Timed Exit"

    ```python
    from nubra_python_sdk.start_sdk import InitNubraSdk, NubraEnv
    from nubra_python_sdk.marketdata.market_data import MarketData
    from nubra_python_sdk.trading.trading_data import NubraTrader
    from nubra_python_sdk.trading.trading_enum import ExchangeEnum
    from nubra_python_sdk.refdata.instruments import InstrumentData

    nubra = InitNubraSdk(NubraEnv.PROD, api_key_login=True)
    instruments = InstrumentData(nubra)
    md = MarketData(nubra)
    trade = NubraTrader(nubra)

    instrument = instruments.get_instrument_by_symbol("ICICIBANK", exchange=ExchangeEnum.NSE)
    ref_id = instrument.ref_id
    tick_size = float(instrument.tick_size)

    def to_tick(price: float) -> float:
        return round(round(price / tick_size) * tick_size, 8)

    quote = md.quote(ref_id=ref_id, levels=5)
    ltp = quote.orderBook.last_traded_price

    result = trade.create_order({
        "refId": ref_id,
        "qty": 1,
        "side": "BUY",
        "deliveryType": "IDAY",
        "priceType": "LIMIT",
        "validityType": "DAY",
        "isMultiLeg": False,
        "executionMode": "ENTRY_AND_EXIT",
        "entryPrice": to_tick(ltp),
        "exitConfig": {
            "exitTime": "2026-06-17T09:21:00.000Z"
        },
        "stratTags": ["python-sdk-v3-timed-exit"],  # Use one tag only. Use hyphens only; no underscores, spaces, colons, plus signs, timestamps, or other special characters.
    })

    print(result)
    ```

    Use this pattern when the order should exit at a specific time.

=== "Timed Entry + Exit"

    ```python
    from nubra_python_sdk.start_sdk import InitNubraSdk, NubraEnv
    from nubra_python_sdk.marketdata.market_data import MarketData
    from nubra_python_sdk.trading.trading_data import NubraTrader
    from nubra_python_sdk.trading.trading_enum import ExchangeEnum
    from nubra_python_sdk.refdata.instruments import InstrumentData

    nubra = InitNubraSdk(NubraEnv.PROD, api_key_login=True)
    instruments = InstrumentData(nubra)
    md = MarketData(nubra)
    trade = NubraTrader(nubra)

    instrument = instruments.get_instrument_by_symbol("ICICIBANK", exchange=ExchangeEnum.NSE)
    ref_id = instrument.ref_id
    tick_size = float(instrument.tick_size)

    def to_tick(price: float) -> float:
        return round(round(price / tick_size) * tick_size, 8)

    quote = md.quote(ref_id=ref_id, levels=5)
    ltp = quote.orderBook.last_traded_price

    result = trade.create_order({
        "refId": ref_id,
        "qty": 1,
        "side": "BUY",
        "deliveryType": "IDAY",
        "priceType": "LIMIT",
        "validityType": "DAY",
        "isMultiLeg": False,
        "executionMode": "ENTRY_AND_EXIT",
        "entryPrice": to_tick(ltp),
        "entryConfig": {
            "entryTime": "2026-06-17T09:20:00.000Z"
        },
        "exitConfig": {
            "exitTime": "2026-06-17T09:21:00.000Z"
        },
        "stratTags": ["python-sdk-v3-timed-entry-exit"],  # Use one tag only. Use hyphens only; no underscores, spaces, colons, plus signs, timestamps, or other special characters.
    })

    print(result)
    ```

    Use this pattern when both the order entry and exit should be time controlled.

<a id="page-trading-orders-place-order--gte-patterns"></a>
## GTE Patterns

These examples map directly to good-till single-order workflows using `validityType: "GTE"` and `goodTillDate`.

For futures and options, the `goodTillDate` must not be beyond the contract expiry; Trading API V3 rejects the order if the good-till date is later than the FNO expiry. For stocks, the good-till date can be up to a maximum of one year.

- good-till limit order
- good-till order with price-based entry trigger

=== "GTE Limit"

    ```python
    from nubra_python_sdk.start_sdk import InitNubraSdk, NubraEnv
    from nubra_python_sdk.marketdata.market_data import MarketData
    from nubra_python_sdk.trading.trading_data import NubraTrader
    from nubra_python_sdk.trading.trading_enum import ExchangeEnum
    from nubra_python_sdk.refdata.instruments import InstrumentData

    nubra = InitNubraSdk(NubraEnv.PROD, api_key_login=True)
    instruments = InstrumentData(nubra)
    md = MarketData(nubra)
    trade = NubraTrader(nubra)

    instrument = instruments.get_instrument_by_symbol("ICICIBANK", exchange=ExchangeEnum.NSE)
    ref_id = instrument.ref_id
    tick_size = float(instrument.tick_size)

    def to_tick(price: float) -> float:
        return round(round(price / tick_size) * tick_size, 8)

    quote = md.quote(ref_id=ref_id, levels=5)
    ltp = quote.orderBook.last_traded_price

    result = trade.create_order({
        "refId": ref_id,
        "qty": 1,
        "side": "BUY",
        "deliveryType": "IDAY",
        "priceType": "LIMIT",
        "validityType": "GTE",
        "isMultiLeg": False,
        "executionMode": "ENTRY",
        "goodTillDate": "2026-10-31T15:10:00.000Z",
        "entryPrice": ltp,
        "stratTags": ["python-sdk-v3-gte-limit"],  # Use one tag only. Use hyphens only; no underscores, spaces, colons, plus signs, timestamps, or other special characters.
    })

    print(result)
    ```

    Use this pattern when the order should stay valid until the supplied good-till time.

=== "GTE With Trigger"

    ```python
    from nubra_python_sdk.start_sdk import InitNubraSdk, NubraEnv
    from nubra_python_sdk.marketdata.market_data import MarketData
    from nubra_python_sdk.trading.trading_data import NubraTrader
    from nubra_python_sdk.trading.trading_enum import ExchangeEnum
    from nubra_python_sdk.refdata.instruments import InstrumentData

    nubra = InitNubraSdk(NubraEnv.PROD, api_key_login=True)
    instruments = InstrumentData(nubra)
    md = MarketData(nubra)
    trade = NubraTrader(nubra)

    instrument = instruments.get_instrument_by_symbol("ICICIBANK", exchange=ExchangeEnum.NSE)
    ref_id = instrument.ref_id
    tick_size = float(instrument.tick_size)

    def to_tick(price: float) -> float:
        return round(round(price / tick_size) * tick_size, 8)

    quote = md.quote(ref_id=ref_id, levels=5)
    ltp = quote.orderBook.last_traded_price

    result = trade.create_order({
        "refId": ref_id,
        "qty": 1,
        "side": "BUY",
        "deliveryType": "IDAY",
        "priceType": "LIMIT",
        "validityType": "GTE",
        "isMultiLeg": False,
        "executionMode": "ENTRY",
        "goodTillDate": "2026-10-31T15:10:00.000Z",
        "entryPrice": to_tick(ltp + 5),
        "entryConfig": {
            "triggers": {
                "ltp": {
                    "atOrAbove": {"value": to_tick(ltp + 5)}
                }
            }
        },
        "stratTags": ["python-sdk-v3-gte-trigger"],  # Use one tag only. Use hyphens only; no underscores, spaces, colons, plus signs, timestamps, or other special characters.
    })

    print(result)
    ```

    Use this pattern when the order should combine good-till validity with a price-based entry trigger.

<a id="page-trading-orders-place-order--execution-modes"></a>
## Execution Modes

Use `executionMode` to match the part of the order lifecycle that the payload is defining.

| Payload shape | `executionMode` | Meaning |
| --- | --- | --- |
| The order has `entryPrice` and/or `entryConfig`, and no `exitConfig`. | `ENTRY` | Entry-only order. Use this for a plain limit entry, a trigger entry, a timed entry, an iceberg entry, or a GTE entry. |
| The order has no `entryPrice` or `entryConfig`, and has `exitConfig` based on an exit trigger. | `EXIT` | Exit-only order. Use this when the payload is only defining the exit side of an already existing/open order or position. |
| The order has `entryPrice` and/or `entryConfig`, and also has `exitConfig`. | `ENTRY_AND_EXIT` | Entry order with attached exits. Use this when Trading API V3 should create the entry and also attach stop-loss, target, trailing stop-loss, or timed-exit conditions. |

!!! important "Execution mode selection"
    The mode should describe the fields present in the same payload. If an order includes only entry fields, use `ENTRY`. If it includes only exit fields, use `EXIT`. If it includes both entry fields and exit fields, use `ENTRY_AND_EXIT`.

<a id="page-trading-orders-place-order--single-order-fields"></a>
## Single Order Fields

| Field | Type | Required | Allowed values / shape | Meaning |
| --- | --- | ---: | --- | --- |
| `refId` | `int` | yes | instrument ref ID | Instrument to trade. |
| `qty` | `int` | yes | positive integer | Quantity for this order. |
| `side` | `str` | yes | `BUY`, `SELL` | Order side. Required for every single-instrument order. |
| `deliveryType` | `str` | yes | `IDAY`, `CNC` | Product / delivery type. |
| `priceType` | `str` | no | `LIMIT`, `MARKET` | Price behavior. |
| `validityType` | `str` | no | `DAY`, `IOC`, `GTE` | Order validity. |
| `goodTillDate` | `str` | no | date/time string | Good-till date for supported good-till workflows. |
| `executionMode` | `str` | yes | `ENTRY`, `EXIT`, `ENTRY_AND_EXIT` | Execution mode for single-order placement. Match this to the entry/exit fields in the payload. |
| `entryPrice` | `int` | conditional | price integer | Limit entry price. Required for limit-price `ENTRY` and `ENTRY_AND_EXIT` payloads. Omit for `MARKET` orders and `EXIT`-only payloads. |
| `entryConfig` | `object` | no | see below | Delayed or trigger-based entry conditions. |
| `exitConfig` | `object` | no | see below | Stop-loss, target, trailing stop, or time exit settings. |
| `icebergInfo` | `object` | no | see below | Iceberg slicing configuration. |
| `algoId` | `str` | no | string | Algo identifier when applicable. |
| `stratTags` | `list[str]` | no | one hyphenated string inside list | Strategy or tracking tag. Pass exactly one tag inside the list. Tag names must use hyphen-separated text only, such as `abc-def`. Do not use underscores, spaces, colons, plus signs, timestamps, or other special characters. |
| `echoFields` | `str` | no | string | Free-form metadata echoed back by Trading API V3. |
| `orderId` | `int` | no | integer | Present in the SDK model but not normally sent for new create requests. |
| `isMultiLeg` | `bool` | yes | `False` | Keep `False` for this page. |
| `legs` | `list` | no | omit | Do not use on this page. Use the Strategy Order page instead. |

<a id="page-trading-orders-place-order--order-condition-fields"></a>
## Order Condition Fields

| Field | Type | Required | Allowed values / shape | Meaning |
| --- | --- | ---: | --- | --- |
| `entryConfig.entryTime` | `str` | no | date/time string | Time at which the entry can activate. |
| `entryConfig.triggers.ltp` | `object` | no | one or more LTP comparisons | Container for LTP trigger comparisons. |
| `entryConfig.triggers.ltp.above.value` | `int` | conditional | price integer | Trigger when the live price moves above the threshold. |
| `entryConfig.triggers.ltp.below.value` | `int` | conditional | price integer | Trigger when the live price moves below the threshold. |
| `entryConfig.triggers.ltp.atOrAbove.value` | `int` | conditional | price integer | Trigger when the live price reaches or exceeds the threshold. |
| `entryConfig.triggers.ltp.atOrBelow.value` | `int` | conditional | price integer | Trigger when the live price reaches or falls below the threshold. |
| `exitConfig.stoplossParams.stoplossTriggerPrice` | `object` | no | `{"value": int}` or `{"disabled": true}` | Stop-loss trigger price wrapper. |
| `exitConfig.stoplossParams.stoplossLimitPrice` | `object` | no | `{"value": int}` or `{"disabled": true}` | Stop-loss limit price wrapper. |
| `exitConfig.stoplossParams.stoplossTrailJump` | `float` | no | number | Trailing stop jump. |
| `exitConfig.targetParams.targetProfitTriggerPrice` | `object` | no | `{"value": int}` or `{"disabled": true}` | Target trigger price wrapper. |
| `exitConfig.targetParams.targetProfitLimitPrice` | `object` | no | `{"value": int}` or `{"disabled": true}` | Target limit price wrapper. |
| `exitConfig.exitTime` | `str` | no | date/time string | Time-based exit. |
| `icebergInfo.numberOfLegs` | `int` | conditional | integer | Number of iceberg slices. Mutually exclusive with `maxQtyPerLeg`. |
| `icebergInfo.maxQtyPerLeg` | `int` | conditional | integer | Maximum quantity per iceberg slice. Mutually exclusive with `numberOfLegs`. |

<a id="page-trading-orders-place-order--order-response-fields"></a>
## Order Response Fields

| Field | Type | Meaning |
| --- | --- | --- |
| `orders` | `list[IntentOrderResponse]` | Created Trading API V3 intent orders. A single-order request normally returns one item. |
| `orders[].intentOrderId` | `int` | Trading API V3 order identifier. |
| `orders[].status` | `str` | Current order status. |
| `orders[].isMulti` | `bool` | `False` for single-instrument orders. |
| `orders[].exchange` | `str` | Exchange. |
| `orders[].refId` | `int` | Instrument reference ID. |
| `orders[].refData` | `RefDataWrapper` | Instrument metadata. |
| `orders[].filledQty` | `int` | Filled quantity. |
| `orders[].orderQty` | `int` | Order quantity. |
| `orders[].deliveryType` | `str` | Delivery type. |
| `orders[].priceType` | `str` | Price type. |
| `orders[].validityType` | `str` | Validity type. |
| `orders[].executionMode` | `str` | Execution mode. |
| `orders[].entryConfig` | `IntentOrderEntryConfig` | Entry conditions as returned by Trading API V3. |
| `orders[].exitConfig` | `list[IntentOrderExitTrigger]` | Exit triggers as returned by Trading API V3. |
| `orders[].stratTags` | `list[str]` | Strategy tag echoed back inside a one-item list. Tag values use hyphen-separated text only. |
| `orders[].echoFields` | `str` | Echo metadata. |
| `orders[].entryPrice` | `int` | Entry price. |
| `orders[].icebergInfo` | `IntentOrderIcebergParamsResp` | Iceberg response fields. |
| `orders[].filledAt` | `str` | Fill timestamp. |
| `orders[].expiryTime` | `str` | Expiry timestamp. |
| `orders[].ltp` | `int` | Latest traded price. |
| `orders[].orderPrice` | `int` | Order price. |
| `orders[].filledPrice` | `int` | Fill price. |
| `orders[].rejectionMsg` | `str` | Rejection reason when rejected. |
| `orders[].timestamps` | `IntentOrderTimestamps` | Lifecycle timestamps. |
| `orders[].positionId` | `str` | Position identifier when available. |
| `orders[].intentOrderType` | `str` | Trading API V3 intent order type. |

<a id="page-trading-orders-place-order--important-rules"></a>
## Important Rules

!!! important-rules "Important Rules"
    - Use a valid `refId` from the instruments APIs before placing the order.
    - `side` is mandatory for this single-order shape.
    - `MARKET` orders are supported in the latest SDK. Use `priceType: "MARKET"` with `validityType: "IOC"` and omit `entryPrice`.
    - Do not send `legs` or `isMultiLeg=True` on this page.
    - Do not set both `icebergInfo.numberOfLegs` and `icebergInfo.maxQtyPerLeg`.
    - Pass only one tag inside `stratTags`, for example `["abc-def"]`.
    - Use hyphen-separated tag names only, for example `abc-def`. Do not use underscores, spaces, colons, plus signs, timestamps, or other special characters.
    - Review [Rate Limits & API Usage](#page-ratelimits) before automating placement.

<a id="page-trading-orders-place-order--what-to-read-next"></a>
## What To Read Next

1. [Place Multiple Orders](#page-trading-orders-place-basket-order)
2. [Place Strategy Order](#page-trading-orders-place-flexi-order)
3. [Get Orders](#page-trading-orders-get-order)

---

Source: docs/python-sdk-v3/trading/orders/place-basket-order.md

<a id="page-trading-orders-place-basket-order"></a>
<a id="page-trading-orders-place-basket-order--place-multiple-orders"></a>
## Place Multiple Orders

`create_order()` places multiple independent Trading API V3 single-instrument orders in one request by passing a Python list of order dictionaries.

Each dictionary in the list is a full single-place-order payload. The same cases documented in [Place Single Order](#page-trading-orders-place-order) can be grouped together here, including limit, AMO, trigger or stop-loss, iceberg, GTE, and timed entry or exit.

!!! note "LLM guidance"
    Use this page when the user wants several independent single orders submitted together. Each list item uses the same field contract as [Place Single Order](#page-trading-orders-place-order): it has `refId`, `qty`, `side`, `deliveryType`, `isMultiLeg: False`, and an `executionMode` that matches that item's entry and exit fields. Do not use this page for one strategy order made from FNO legs; use [Place Strategy Order](#page-trading-orders-place-flexi-order) for `isMultiLeg=True`.

All examples on this page assume the SDK client is initialized for the target environment. The account-side Sentinel/OMS flag must also be enabled before V3 trading requests will execute.

<a id="page-trading-orders-place-basket-order--basic-usage"></a>
## Basic Usage

```python
from nubra_python_sdk.start_sdk import InitNubraSdk, NubraEnv
from nubra_python_sdk.refdata.instruments import InstrumentData
from nubra_python_sdk.marketdata.market_data import MarketData
from nubra_python_sdk.trading.trading_data import NubraTrader
from nubra_python_sdk.trading.trading_enum import ExchangeEnum

nubra = InitNubraSdk(NubraEnv.PROD, api_key_login=True)
instruments = InstrumentData(nubra)
market_data = MarketData(nubra)
trader = NubraTrader(nubra)

icici_ref_id = instruments.get_instrument_by_symbol("ICICIBANK", exchange=ExchangeEnum.NSE).ref_id
reliance_ref_id = instruments.get_instrument_by_symbol("RELIANCE", exchange=ExchangeEnum.NSE).ref_id

icici_ltp = market_data.quote(ref_id=icici_ref_id, levels=1).orderBook.last_traded_price
reliance_ltp = market_data.quote(ref_id=reliance_ref_id, levels=1).orderBook.last_traded_price

result = trader.create_order([
    {
        "refId": icici_ref_id,
        "qty": 1,
        "side": "BUY",
        "deliveryType": "IDAY",
        "priceType": "LIMIT",
        "validityType": "DAY",
        "isMultiLeg": False,
        "executionMode": "ENTRY",
        "entryPrice": icici_ltp,
        "stratTags": ["python-sdk-v3-multi-limit-icici"],  # Use one tag only. Use hyphens only; no underscores, spaces, colons, plus signs, timestamps, or other special characters.
    },
    {
        "refId": reliance_ref_id,
        "qty": 1,
        "side": "SELL",
        "deliveryType": "IDAY",
        "priceType": "LIMIT",
        "validityType": "DAY",
        "isMultiLeg": False,
        "executionMode": "ENTRY",
        "entryPrice": reliance_ltp,
        "stratTags": ["python-sdk-v3-multi-limit-reliance"],  # Use one tag only. Use hyphens only; no underscores, spaces, colons, plus signs, timestamps, or other special characters.
    }
])

print(result)
```

<a id="page-trading-orders-place-basket-order--example-order-patterns"></a>
## Example Order Patterns

These examples show how to send multiple independent orders in one `create_order()` request using a list of single-order payloads with different `refId` values.

- use one payload per order inside the list
- mix any supported single-place-order case inside the same multi-order request
- keep the order-specific fields inside each item
- set `isMultiLeg: False` and the correct `executionMode` inside each item
- add `entryConfig` or `exitConfig` only for the orders that require it

=== "Limit + Market"

    ```python
    from nubra_python_sdk.start_sdk import InitNubraSdk, NubraEnv
    from nubra_python_sdk.refdata.instruments import InstrumentData
    from nubra_python_sdk.marketdata.market_data import MarketData
    from nubra_python_sdk.trading.trading_data import NubraTrader
    from nubra_python_sdk.trading.trading_enum import ExchangeEnum

    nubra = InitNubraSdk(NubraEnv.PROD, api_key_login=True)
    instruments = InstrumentData(nubra)
    market_data = MarketData(nubra)
    trader = NubraTrader(nubra)

    icici_instrument = instruments.get_instrument_by_symbol("ICICIBANK", exchange=ExchangeEnum.NSE)
    reliance_instrument = instruments.get_instrument_by_symbol("RELIANCE", exchange=ExchangeEnum.NSE)
    icici_ref_id = icici_instrument.ref_id
    reliance_ref_id = reliance_instrument.ref_id
    icici_ltp = market_data.quote(ref_id=icici_ref_id, levels=1).orderBook.last_traded_price
    reliance_ltp = market_data.quote(ref_id=reliance_ref_id, levels=1).orderBook.last_traded_price
    reliance_tick = float(reliance_instrument.tick_size)

    def to_tick(price: float, tick_size: float) -> float:
        return round(round(price / tick_size) * tick_size, 8)

    result = trader.create_order([
        {
            "refId": icici_ref_id,
            "qty": 1,
            "side": "BUY",
            "deliveryType": "IDAY",
            "priceType": "LIMIT",
            "validityType": "DAY",
            "isMultiLeg": False,
            "executionMode": "ENTRY",
            "entryPrice": icici_ltp,
            "stratTags": ["python-sdk-v3-multi-limit-icici"],  # Use one tag only. Use hyphens only; no underscores, spaces, colons, plus signs, timestamps, or other special characters.
        },
        {
            "refId": reliance_ref_id,
            "qty": 1,
            "side": "SELL",
            "deliveryType": "IDAY",
            "priceType": "MARKET",
            "validityType": "IOC",
            "isMultiLeg": False,
            "executionMode": "ENTRY",
            "stratTags": ["python-sdk-v3-multi-market-reliance"],  # Use one tag only. Use hyphens only; no underscores, spaces, colons, plus signs, timestamps, or other special characters.
        }
    ])

    print(result)
    ```

    Use this pattern when one independent item should remain limit-based and another should execute as a market order. For market items, use `validityType: "IOC"` and omit `entryPrice`.

=== "Two Limit Orders"

    ```python
    from nubra_python_sdk.start_sdk import InitNubraSdk, NubraEnv
    from nubra_python_sdk.refdata.instruments import InstrumentData
    from nubra_python_sdk.marketdata.market_data import MarketData
    from nubra_python_sdk.trading.trading_data import NubraTrader
    from nubra_python_sdk.trading.trading_enum import ExchangeEnum

    nubra = InitNubraSdk(NubraEnv.PROD, api_key_login=True)
    instruments = InstrumentData(nubra)
    market_data = MarketData(nubra)
    trader = NubraTrader(nubra)

    icici_ref_id = instruments.get_instrument_by_symbol("ICICIBANK", exchange=ExchangeEnum.NSE).ref_id
    reliance_ref_id = instruments.get_instrument_by_symbol("RELIANCE", exchange=ExchangeEnum.NSE).ref_id

    icici_ltp = market_data.quote(ref_id=icici_ref_id, levels=1).orderBook.last_traded_price
    reliance_ltp = market_data.quote(ref_id=reliance_ref_id, levels=1).orderBook.last_traded_price

    result = trader.create_order([
        {
            "refId": icici_ref_id,
            "qty": 1,
            "side": "BUY",
            "deliveryType": "IDAY",
            "priceType": "LIMIT",
            "validityType": "DAY",
            "isMultiLeg": False,
            "executionMode": "ENTRY",
            "entryPrice": icici_ltp,
            "stratTags": ["python-sdk-v3-multi-limit-icici"],  # Use one tag only. Use hyphens only; no underscores, spaces, colons, plus signs, timestamps, or other special characters.
        },
        {
            "refId": reliance_ref_id,
            "qty": 1,
            "side": "SELL",
            "deliveryType": "IDAY",
            "priceType": "LIMIT",
            "validityType": "DAY",
            "isMultiLeg": False,
            "executionMode": "ENTRY",
            "entryPrice": reliance_ltp,
            "stratTags": ["python-sdk-v3-multi-limit-reliance"],  # Use one tag only. Use hyphens only; no underscores, spaces, colons, plus signs, timestamps, or other special characters.
        }
    ])

    print(result)
    ```

    Use this pattern when each order is a standard limit order and no order-specific trigger or exit fields are required.

=== "Limit + Stoploss"

    ```python
    from nubra_python_sdk.start_sdk import InitNubraSdk, NubraEnv
    from nubra_python_sdk.refdata.instruments import InstrumentData
    from nubra_python_sdk.marketdata.market_data import MarketData
    from nubra_python_sdk.trading.trading_data import NubraTrader
    from nubra_python_sdk.trading.trading_enum import ExchangeEnum

    nubra = InitNubraSdk(NubraEnv.PROD, api_key_login=True)
    instruments = InstrumentData(nubra)
    market_data = MarketData(nubra)
    trader = NubraTrader(nubra)

    icici_ref_id = instruments.get_instrument_by_symbol("ICICIBANK", exchange=ExchangeEnum.NSE).ref_id
    reliance_ref_id = instruments.get_instrument_by_symbol("RELIANCE", exchange=ExchangeEnum.NSE).ref_id

    icici_ltp = market_data.quote(ref_id=icici_ref_id, levels=1).orderBook.last_traded_price
    reliance_ltp = market_data.quote(ref_id=reliance_ref_id, levels=1).orderBook.last_traded_price

    result = trader.create_order([
        {
            "refId": icici_ref_id,
            "qty": 1,
            "side": "BUY",
            "deliveryType": "IDAY",
            "priceType": "LIMIT",
            "validityType": "DAY",
            "isMultiLeg": False,
            "executionMode": "ENTRY",
            "entryPrice": icici_ltp,
            "stratTags": ["python-sdk-v3-multi-limit-icici"],  # Use one tag only. Use hyphens only; no underscores, spaces, colons, plus signs, timestamps, or other special characters.
        },
        {
            "refId": reliance_ref_id,
            "qty": 1,
            "side": "BUY",
            "deliveryType": "IDAY",
            "priceType": "LIMIT",
            "validityType": "DAY",
            "isMultiLeg": False,
            "executionMode": "ENTRY_AND_EXIT",
            "entryPrice": reliance_ltp,
            "exitConfig": {
                "stoplossParams": {
                    "stoplossTriggerPrice": {"value": to_tick(reliance_ltp - 20, reliance_tick)},
                    "stoplossLimitPrice": {"value": to_tick(reliance_ltp - 30, reliance_tick)}
                }
            },
            "stratTags": ["python-sdk-v3-multi-stoploss-reliance"],  # Use one tag only. Use hyphens only; no underscores, spaces, colons, plus signs, timestamps, or other special characters.
        }
    ])

    print(result)
    ```

    Use this pattern when one independent order is a plain limit order and another independent order carries a stop-loss exit.

=== "GTE + Limit"

    ```python
    from nubra_python_sdk.start_sdk import InitNubraSdk, NubraEnv
    from nubra_python_sdk.refdata.instruments import InstrumentData
    from nubra_python_sdk.marketdata.market_data import MarketData
    from nubra_python_sdk.trading.trading_data import NubraTrader
    from nubra_python_sdk.trading.trading_enum import ExchangeEnum

    nubra = InitNubraSdk(NubraEnv.PROD, api_key_login=True)
    instruments = InstrumentData(nubra)
    market_data = MarketData(nubra)
    trader = NubraTrader(nubra)

    icici_instrument = instruments.get_instrument_by_symbol("ICICIBANK", exchange=ExchangeEnum.NSE)
    reliance_instrument = instruments.get_instrument_by_symbol("RELIANCE", exchange=ExchangeEnum.NSE)
    icici_ref_id = icici_instrument.ref_id
    reliance_ref_id = reliance_instrument.ref_id

    icici_ltp = market_data.quote(ref_id=icici_ref_id, levels=1).orderBook.last_traded_price
    reliance_ltp = market_data.quote(ref_id=reliance_ref_id, levels=1).orderBook.last_traded_price
    icici_tick = float(icici_instrument.tick_size)

    def to_tick(price: float, tick_size: float) -> float:
        return round(round(price / tick_size) * tick_size, 8)

    entry_price = to_tick(icici_ltp + 5, icici_tick)

    result = trader.create_order([
        {
            "refId": icici_ref_id,
            "qty": 1,
            "side": "BUY",
            "deliveryType": "IDAY",
            "priceType": "LIMIT",
            "validityType": "GTE",
            "goodTillDate": "2026-10-31T15:10:00.000Z",
            "isMultiLeg": False,
            "executionMode": "ENTRY_AND_EXIT",
            "entryPrice": entry_price,
            "entryConfig": {
                "entryTime": "2026-06-17T09:20:00.000Z",
                "triggers": {
                    "ltp": {
                        "atOrAbove": {"value": entry_price}
                    }
                }
            },
            "exitConfig": {
                "stoplossParams": {
                    "stoplossTriggerPrice": {"value": to_tick(icici_ltp - 20, icici_tick)},
                    "stoplossLimitPrice": {"value": to_tick(icici_ltp - 30, icici_tick)},
                    "stoplossTrailJump": 5
                },
                "targetParams": {
                    "targetProfitTriggerPrice": {"value": to_tick(icici_ltp + 60, icici_tick)},
                    "targetProfitLimitPrice": {"value": to_tick(icici_ltp + 70, icici_tick)}
                }
            },
            "stratTags": ["python-sdk-v3-multi-gte-icici"],  # Use one tag only. Use hyphens only; no underscores, spaces, colons, plus signs, timestamps, or other special characters.
        },
        {
            "refId": reliance_ref_id,
            "qty": 1,
            "side": "SELL",
            "deliveryType": "IDAY",
            "priceType": "LIMIT",
            "validityType": "DAY",
            "isMultiLeg": False,
            "executionMode": "ENTRY",
            "entryPrice": reliance_ltp,
            "stratTags": ["python-sdk-v3-multi-limit-reliance"],  # Use one tag only. Use hyphens only; no underscores, spaces, colons, plus signs, timestamps, or other special characters.
        }
    ])

    print(result)
    ```

    Use this pattern when one item needs a good-till order with trigger entry, stop-loss, trailing stop-loss, and target controls, while another independent item remains a simple limit order.

<a id="page-trading-orders-place-basket-order--execution-modes"></a>
## Execution Modes

Each item inside the list uses the same `executionMode` rules as [Place Single Order](#page-trading-orders-place-order).

| Item payload shape | `executionMode` | Meaning |
| --- | --- | --- |
| The item has `entryPrice` and/or `entryConfig`, and no `exitConfig`. | `ENTRY` | Entry-only order item. |
| The item has no `entryPrice` or `entryConfig`, and has `exitConfig` based on an exit trigger. | `EXIT` | Exit-only order item. |
| The item has `entryPrice` and/or `entryConfig`, and also has `exitConfig`. | `ENTRY_AND_EXIT` | Entry order item with attached exits. |

!!! important "Per-item execution mode"
    In a multi-order payload, `executionMode` is set per list item. One item can be `ENTRY`, while another item in the same list can be `ENTRY_AND_EXIT`.

<a id="page-trading-orders-place-basket-order--list-item-fields"></a>
## List Item Fields

| Field | Type | Required | Allowed values / shape | Meaning |
| --- | --- | ---: | --- | --- |
| list input | `list[IntentOrderStruct]` | yes | non-empty list | Independent single-order payloads passed directly to `create_order()`. |
| `refId` | `int` | yes | instrument ref ID | Instrument for that order. |
| `qty` | `int` | yes | positive integer | Quantity for that order. |
| `side` | `str` | yes | `BUY`, `SELL` | Side for that order. |
| `deliveryType` | `str` | yes | `IDAY`, `CNC` | Product / delivery type. |
| `priceType` | `str` | no | `LIMIT`, `MARKET` | Price behavior. |
| `validityType` | `str` | no | `DAY`, `IOC`, `GTE` | Order validity. |
| `goodTillDate` | `str` | no | date/time string | Good-till date for supported good-till workflows. |
| `executionMode` | `str` | yes | `ENTRY`, `EXIT`, `ENTRY_AND_EXIT` | Execution mode for that order item. Match this to the entry and exit fields in the same item. |
| `entryPrice` | `int` | conditional | price integer | Limit entry price for that order. Required for limit-price `ENTRY` and `ENTRY_AND_EXIT` items. Omit for `MARKET` items and `EXIT`-only items. |
| `entryConfig` | `object` | no | `entryTime`, `triggers[]` | Delayed or trigger-based entry conditions. |
| `exitConfig` | `object` | no | stop-loss, target, exit time | Exit conditions for that independent order. |
| `icebergInfo` | `object` | no | `numberOfLegs` or `maxQtyPerLeg` | Iceberg slicing for that order. |
| `algoId` | `str` | no | string | Algo identifier when applicable. |
| `stratTags` | `list[str]` | no | one hyphenated string inside list | Strategy or tracking tag. Pass exactly one tag inside the list. Tag names must use hyphen-separated text only, such as `abc-def`. Do not use underscores, spaces, colons, plus signs, timestamps, or other special characters. |
| `echoFields` | `str` | no | string | Free-form metadata echoed back by Trading API V3. |
| `orderId` | `int` | no | integer | Present in the SDK model but not normally sent for new create requests. |
| `isMultiLeg` | `bool` | yes | `False` | Keep `False` for every item on this page. |
| `legs` | `list` | no | omit | Do not use on this page. Use the Strategy Order page instead. |

<a id="page-trading-orders-place-basket-order--nested-condition-fields"></a>
## Nested Condition Fields

| Field | Type | Required | Allowed values / shape | Meaning |
| --- | --- | ---: | --- | --- |
| `entryConfig.entryTime` | `str` | no | date/time string | Entry activation time for that order. |
| `entryConfig.triggers.ltp.above.value` | `int` | conditional | price integer | Trigger when the live price moves above the threshold. |
| `entryConfig.triggers.ltp.below.value` | `int` | conditional | price integer | Trigger when the live price moves below the threshold. |
| `entryConfig.triggers.ltp.atOrAbove.value` | `int` | conditional | price integer | Trigger when the live price reaches or exceeds the threshold. |
| `entryConfig.triggers.ltp.atOrBelow.value` | `int` | conditional | price integer | Trigger when the live price reaches or falls below the threshold. |
| `exitConfig.stoplossParams.stoplossTriggerPrice` | `object` | no | `{"value": int}` or `{"disabled": true}` | Stop-loss trigger price wrapper. |
| `exitConfig.stoplossParams.stoplossLimitPrice` | `object` | no | `{"value": int}` or `{"disabled": true}` | Stop-loss limit price wrapper. |
| `exitConfig.stoplossParams.stoplossTrailJump` | `float` | no | number | Trailing stop jump. |
| `exitConfig.targetParams.targetProfitTriggerPrice` | `object` | no | `{"value": int}` or `{"disabled": true}` | Target trigger price wrapper. |
| `exitConfig.targetParams.targetProfitLimitPrice` | `object` | no | `{"value": int}` or `{"disabled": true}` | Target limit price wrapper. |
| `exitConfig.exitTime` | `str` | no | date/time string | Time-based exit. |
| `icebergInfo.numberOfLegs` | `int` | conditional | integer | Number of iceberg slices. Mutually exclusive with `maxQtyPerLeg`. |
| `icebergInfo.maxQtyPerLeg` | `int` | conditional | integer | Maximum quantity per iceberg slice. Mutually exclusive with `numberOfLegs`. |

<a id="page-trading-orders-place-basket-order--response-fields"></a>
## Response Fields

| Field | Type | Meaning |
| --- | --- | --- |
| `orders` | `list[IntentOrderResponse]` | One response item per submitted independent order. |
| `orders[].intentOrderId` | `int` | Trading API V3 order identifier. |
| `orders[].status` | `str` | Current order status. |
| `orders[].isMulti` | `bool` | `False` for these independent single orders. |
| `orders[].refId` | `int` | Instrument reference ID. |
| `orders[].refData` | `RefDataWrapper` | Instrument metadata. |
| `orders[].orderQty` | `int` | Order quantity. |
| `orders[].filledQty` | `int` | Filled quantity. |
| `orders[].deliveryType` | `str` | Delivery type. |
| `orders[].priceType` | `str` | Price type. |
| `orders[].validityType` | `str` | Validity type. |
| `orders[].executionMode` | `str` | Execution mode for that returned order item. |
| `orders[].entryConfig` | `IntentOrderEntryConfig` | Entry conditions as returned by Trading API V3. |
| `orders[].exitConfig` | `list[IntentOrderExitTrigger]` | Exit triggers as returned by Trading API V3. |
| `orders[].stratTags` | `list[str]` | Strategy tag echoed back inside a one-item list. Tag values use hyphen-separated text only. |
| `orders[].echoFields` | `str` | Echo metadata. |
| `orders[].rejectionMsg` | `str` | Rejection reason when rejected. |
| `orders[].timestamps` | `IntentOrderTimestamps` | Lifecycle timestamps. |

<a id="page-trading-orders-place-basket-order--important-rules"></a>
## Important Rules

!!! important-rules "Important Rules"
    - `orders` must be non-empty.
    - Every item is validated independently.
    - Every item needs its own `refId`, `qty`, `side`, `deliveryType`, `isMultiLeg: False`, and `executionMode`.
    - `MARKET` items are supported. Use `priceType: "MARKET"` with `validityType: "IOC"` and omit `entryPrice` for those items.
    - Do not use `isMultiLeg=True` or `legs` here; that creates one leg-based strategy order, not multiple independent single orders.
    - Pass only one tag inside `stratTags`, for example `["abc-def"]`.
    - Use hyphen-separated tag names only, for example `abc-def`. Do not use underscores, spaces, colons, plus signs, timestamps, or other special characters.

<a id="page-trading-orders-place-basket-order--what-to-read-next"></a>
## What To Read Next

1. [Place Single Order](#page-trading-orders-place-order)
2. [Place Strategy Order](#page-trading-orders-place-flexi-order)
3. [Get Margin](#page-trading-orders-get-margin)

---

Source: docs/python-sdk-v3/trading/orders/place-flexi-order.md

<a id="page-trading-orders-place-flexi-order"></a>
<a id="page-trading-orders-place-flexi-order--place-strategy-order"></a>
## Place Strategy Order

`create_order()` places one leg-based Trading API V3 FNO strategy order when the order object sets `isMultiLeg=True` and provides a non-empty `legs` list.

Strategy orders help users build complex FNO strategies with ease by grouping multiple option or future legs into one strategy order.

With basket-level execution, users can choose strategy-level entry and/or exit configs. Both time-based and price-based entry and exits are possible, along with trailing stop-loss and other trigger configurations.

!!! note "LLM guidance"
    Use this page for one strategy order composed from FNO legs. This shape omits top-level `refId`, requires `isMultiLeg=True`, sets the strategy-level `side`, and uses `legs[].refId` plus signed `legs[].unitQty`. Set `executionMode` based on the top-level entry and exit fields. Do not use this page for multiple independent single orders; use [Place Multiple Orders](#page-trading-orders-place-basket-order).

All examples on this page assume the SDK client is initialized for the target environment. The account-side Sentinel/OMS flag must also be enabled before V3 trading requests will execute.

!!! important "Price and quantity format"
    Trading API V3 examples on this page use rupee prices snapped to the live contract `tick_size`. For strategy quantities, use `qty` as the common executable base quantity derived from the leg lot sizes, and use `legs[].unitQty` as the lot multiplier for each leg. For example, if both legs trade in `65`-lot contracts, set `qty: 65` for one strategy unit and `unitQty: 1` on each leg. If you want to scale the whole strategy to two strategy units, set `qty: 130`. If you want two lots only on one leg, keep the same base `qty` and set that leg's `unitQty: 2`. Use a negative `unitQty` for short legs.

<a id="page-trading-orders-place-flexi-order--basic-usage"></a>
## Basic Usage

```python
from datetime import datetime
from nubra_python_sdk.refdata.instruments import InstrumentData
from nubra_python_sdk.marketdata.market_data import MarketData
from nubra_python_sdk.start_sdk import InitNubraSdk, NubraEnv
from nubra_python_sdk.trading.trading_data import NubraTrader

nubra = InitNubraSdk(NubraEnv.PROD, api_key_login=True)
instruments = InstrumentData(nubra)
market_data = MarketData(nubra)
trader = NubraTrader(nubra)

def get_option_contract(asset, strike, expiry, option_type):
    expiry_key = datetime.strptime(expiry, "%d-%m-%Y").strftime("%Y%m%d")
    result = instruments.get_instruments_by_pattern([{
        "exchange": "NSE",
        "asset": asset,
        "strike_price": str(strike * 100),
        "expiry": expiry_key,
        "option_type": option_type,
    }])
    if not result:
        raise ValueError(f"No contract found for {asset} {strike} {expiry} {option_type}")
    instrument = result[0]
    quote = market_data.quote(ref_id=instrument.ref_id, levels=1)
    return {
        "ref_id": int(instrument.ref_id),
        "lot_size": int(instrument.lot_size),
        "tick_size": float(instrument.tick_size),
        "ltp": float(quote.orderBook.last_traded_price),
    }

def to_tick(price: float, tick_size: float) -> float:
    return round(round(price / tick_size) * tick_size, 2)

long_call = get_option_contract("NIFTY", 23400, "16-06-2026", "CE")
long_put = get_option_contract("NIFTY", 23400, "16-06-2026", "PE")
lot_size = long_call["lot_size"]
tick_size = long_call["tick_size"]
entry_price = to_tick(long_call["ltp"] + long_put["ltp"], tick_size)

result = trader.create_order({
    "isMultiLeg": True,
    "qty": lot_size,
    "side": "BUY",
    "deliveryType": "CNC",
    "priceType": "LIMIT",
    "validityType": "DAY",
    "executionMode": "ENTRY_AND_EXIT",
    "entryPrice": entry_price,
    "legs": [
        {"refId": long_call["ref_id"], "unitQty": 1},
        {"refId": long_put["ref_id"], "unitQty": 1}
    ],
    "entryConfig": {
        "triggers": {
            "ltp": {
                "atOrAbove": {"value": to_tick(entry_price + 10, tick_size)}
            }
        }
    },
    "exitConfig": {
        "stoplossParams": {
            "stoplossTriggerPrice": {"value": to_tick(entry_price - 40, tick_size)},
            "stoplossLimitPrice": {"value": to_tick(entry_price - 50, tick_size)}
        },
        "targetParams": {
            "targetProfitTriggerPrice": {"value": to_tick(entry_price + 80, tick_size)},
            "targetProfitLimitPrice": {"value": to_tick(entry_price + 70, tick_size)}
        }
    },
    "stratTags": ["python-sdk-v3-nifty-buy-straddle"],  # Use one tag only. Use hyphens only; no underscores, spaces, colons, plus signs, timestamps, or other special characters.
})

print(result)
```

<a id="page-trading-orders-place-flexi-order--example-order-patterns"></a>
## Example Order Patterns

These examples show common option strategy orders built with Trading API V3 multi-leg payloads.

- each leg is passed through `legs`
- strategy-level pricing and controls stay on the top-level order object
- option `refId` values are resolved dynamically before order placement
- set `isMultiLeg: True`, set strategy `side: "BUY"`, omit top-level `refId`, and set the correct `executionMode`
- use `qty` as the common executable base quantity for the strategy and `legs[].unitQty` as the signed lot multiplier for each leg
- strategy orders can combine `validityType: "GTE"`, `goodTillDate`, price and time entry, stop-loss, trailing stop-loss, and target in the same payload
- if you use `validityType: "GTE"`, do not add `exitConfig.exitTime`
- resolve `lot_size` and `tick_size` from instruments instead of hardcoding values such as `65`

=== "Straddle"

    ```python
    from datetime import datetime
    from nubra_python_sdk.refdata.instruments import InstrumentData
    from nubra_python_sdk.marketdata.market_data import MarketData
    from nubra_python_sdk.start_sdk import InitNubraSdk, NubraEnv
    from nubra_python_sdk.trading.trading_data import NubraTrader
        
    nubra = InitNubraSdk(NubraEnv.PROD, api_key_login=True)
    instruments = InstrumentData(nubra)
    market_data = MarketData(nubra)
    trader = NubraTrader(nubra)

    def get_option_contract(asset, strike, expiry, option_type):
        expiry_key = datetime.strptime(expiry, "%d-%m-%Y").strftime("%Y%m%d")
        matches = instruments.get_instruments_by_pattern([{
            "exchange": "NSE",
            "asset": asset,
            "strike_price": str(strike * 100),
            "expiry": expiry_key,
            "option_type": option_type,
        }])
        if not matches:
            raise ValueError(f"No contract found for {asset} {strike} {expiry} {option_type}")
        contract = matches[0]
        quote = market_data.quote(ref_id=contract.ref_id, levels=1)
        return {
            "ref_id": contract.ref_id,
            "ltp": quote.orderBook.last_traded_price,
            "lot_size": int(contract.lot_size),
        }

    long_call = get_option_contract("NIFTY", 23400, "16-06-2026", "CE")
    long_put = get_option_contract("NIFTY", 23400, "16-06-2026", "PE")
    lot_size = long_call["lot_size"]
    entry_price = max(long_call["ltp"] + long_put["ltp"], 1)

    result = trader.create_order({
        "isMultiLeg": True,
        "qty": lot_size,
        "side": "BUY",
        "deliveryType": "CNC",
        "priceType": "LIMIT",
        "validityType": "DAY",
        "executionMode": "ENTRY",
        "entryPrice": entry_price,
        "legs": [
            {"refId": long_call["ref_id"], "unitQty": 1},
            {"refId": long_put["ref_id"], "unitQty": 1}
        ],
        "stratTags": ["python-sdk-v3-nifty-buy-straddle"],  # Use one tag only. Use hyphens only; no underscores, spaces, colons, plus signs, timestamps, or other special characters.
    })

    print(result)
    ```

    Use this pattern for a two-leg same-strike buy straddle strategy.

=== "Strangle"

    ```python
    from datetime import datetime
    from nubra_python_sdk.refdata.instruments import InstrumentData
    from nubra_python_sdk.marketdata.market_data import MarketData
    from nubra_python_sdk.start_sdk import InitNubraSdk, NubraEnv
    from nubra_python_sdk.trading.trading_data import NubraTrader
        
    nubra = InitNubraSdk(NubraEnv.PROD, api_key_login=True)
    instruments = InstrumentData(nubra)
    market_data = MarketData(nubra)
    trader = NubraTrader(nubra)

    def get_option_contract(asset, strike, expiry, option_type):
        expiry_key = datetime.strptime(expiry, "%d-%m-%Y").strftime("%Y%m%d")
        matches = instruments.get_instruments_by_pattern([{
            "exchange": "NSE",
            "asset": asset,
            "strike_price": str(strike * 100),
            "expiry": expiry_key,
            "option_type": option_type,
        }])
        if not matches:
            raise ValueError(f"No contract found for {asset} {strike} {expiry} {option_type}")
        contract = matches[0]
        quote = market_data.quote(ref_id=contract.ref_id, levels=1)
        return {
            "ref_id": contract.ref_id,
            "ltp": quote.orderBook.last_traded_price,
            "lot_size": int(contract.lot_size),
        }

    long_call = get_option_contract("NIFTY", 23600, "16-06-2026", "CE")
    long_put = get_option_contract("NIFTY", 23200, "16-06-2026", "PE")
    lot_size = long_call["lot_size"]
    entry_price = max(long_call["ltp"] + long_put["ltp"], 1)

    result = trader.create_order({
        "isMultiLeg": True,
        "qty": lot_size,
        "side": "BUY",
        "deliveryType": "CNC",
        "priceType": "LIMIT",
        "validityType": "DAY",
        "executionMode": "ENTRY",
        "entryPrice": entry_price,
        "legs": [
            {"refId": long_call["ref_id"], "unitQty": 1},
            {"refId": long_put["ref_id"], "unitQty": 1}
        ],
        "stratTags": ["python-sdk-v3-nifty-buy-strangle"],  # Use one tag only. Use hyphens only; no underscores, spaces, colons, plus signs, timestamps, or other special characters.
    })

    print(result)
    ```

    Use this pattern for a two-leg buy strangle strategy with different call and put strikes.

=== "Bull Call Spread"

    ```python
    from datetime import datetime
    from nubra_python_sdk.refdata.instruments import InstrumentData
    from nubra_python_sdk.marketdata.market_data import MarketData
    from nubra_python_sdk.start_sdk import InitNubraSdk, NubraEnv
    from nubra_python_sdk.trading.trading_data import NubraTrader
        
    nubra = InitNubraSdk(NubraEnv.PROD, api_key_login=True)
    instruments = InstrumentData(nubra)
    market_data = MarketData(nubra)
    trader = NubraTrader(nubra)

    def get_option_contract(asset, strike, expiry, option_type):
        expiry_key = datetime.strptime(expiry, "%d-%m-%Y").strftime("%Y%m%d")
        matches = instruments.get_instruments_by_pattern([{
            "exchange": "NSE",
            "asset": asset,
            "strike_price": str(strike * 100),
            "expiry": expiry_key,
            "option_type": option_type,
        }])
        if not matches:
            raise ValueError(f"No contract found for {asset} {strike} {expiry} {option_type}")
        contract = matches[0]
        quote = market_data.quote(ref_id=contract.ref_id, levels=1)
        return {
            "ref_id": contract.ref_id,
            "ltp": quote.orderBook.last_traded_price,
            "lot_size": int(contract.lot_size),
            "tick_size": int(contract.tick_size),
        }

    def to_tick(price, tick_size):
        return max(int(round(price / tick_size) * tick_size), tick_size)

    long_call = get_option_contract("NIFTY", 23400, "16-06-2026", "CE")
    short_call = get_option_contract("NIFTY", 23600, "16-06-2026", "CE")
    lot_size = long_call["lot_size"]
    tick_size = long_call["tick_size"]

    entry_price = to_tick(max(long_call["ltp"] - short_call["ltp"], tick_size), tick_size)
    stoploss_trigger = to_tick(max(entry_price - 40, tick_size), tick_size)
    stoploss_limit = to_tick(max(entry_price - 50, tick_size), tick_size)
    target_trigger = to_tick(entry_price + 80, tick_size)
    target_limit = to_tick(entry_price + 70, tick_size)

    result = trader.create_order({
        "isMultiLeg": True,
        "qty": lot_size,
        "side": "BUY",
        "deliveryType": "CNC",
        "priceType": "LIMIT",
        "validityType": "GTE",
        "goodTillDate": "2026-10-16T15:10:00.000Z",
        "executionMode": "ENTRY_AND_EXIT",
        "entryPrice": entry_price,
        "legs": [
            {"refId": long_call["ref_id"], "unitQty": 1},
            {"refId": short_call["ref_id"], "unitQty": -1}
        ],
        "entryConfig": {
            "entryTime": "2026-10-16T09:20:00.000Z",
            "triggers": {
                "ltp": {
                    "atOrAbove": {"value": to_tick(entry_price + 10, tick_size)}
                }
            }
        },
        "exitConfig": {
            "stoplossParams": {
                "stoplossTriggerPrice": {"value": stoploss_trigger},
                "stoplossLimitPrice": {"value": stoploss_limit},
                "stoplossTrailJump": 5
            },
            "targetParams": {
                "targetProfitTriggerPrice": {"value": target_trigger},
                "targetProfitLimitPrice": {"value": target_limit}
            }
        },
        "stratTags": ["python-sdk-v3-nifty-bull-call-flexible"],  # Use one tag only. Use hyphens only; no underscores, spaces, colons, plus signs, timestamps, or other special characters.
    })

    print(result)
    ```

    Use this pattern for a two-leg bull call spread that combines good-till validity, price and time entry, stop-loss, trailing stop-loss, and target controls.
    Replace the sample `entryTime` and `goodTillDate` values before running the code. They are illustrative placeholders and should be updated to valid values for your current testing window.

=== "Iron Condor"

    ```python
    from datetime import datetime
    from nubra_python_sdk.refdata.instruments import InstrumentData
    from nubra_python_sdk.marketdata.market_data import MarketData
    from nubra_python_sdk.start_sdk import InitNubraSdk, NubraEnv
    from nubra_python_sdk.trading.trading_data import NubraTrader
        
    nubra = InitNubraSdk(NubraEnv.PROD, api_key_login=True)
    instruments = InstrumentData(nubra)
    market_data = MarketData(nubra)
    trader = NubraTrader(nubra)

    def get_option_contract(asset, strike, expiry, option_type):
        expiry_key = datetime.strptime(expiry, "%d-%m-%Y").strftime("%Y%m%d")
        matches = instruments.get_instruments_by_pattern([{
            "exchange": "NSE",
            "asset": asset,
            "strike_price": str(strike * 100),
            "expiry": expiry_key,
            "option_type": option_type,
        }])
        if not matches:
            raise ValueError(f"No contract found for {asset} {strike} {expiry} {option_type}")
        contract = matches[0]
        quote = market_data.quote(ref_id=contract.ref_id, levels=1)
        return {
            "ref_id": contract.ref_id,
            "ltp": quote.orderBook.last_traded_price,
            "lot_size": int(contract.lot_size),
        }

    long_put = get_option_contract("NIFTY", 23000, "16-06-2026", "PE")
    short_put = get_option_contract("NIFTY", 23200, "16-06-2026", "PE")
    short_call = get_option_contract("NIFTY", 23600, "16-06-2026", "CE")
    long_call = get_option_contract("NIFTY", 23800, "16-06-2026", "CE")
    lot_size = long_put["lot_size"]
    entry_price = max(long_put["ltp"] - short_put["ltp"] - short_call["ltp"] + long_call["ltp"], 1)

    result = trader.create_order({
        "isMultiLeg": True,
        "qty": lot_size,
        "side": "BUY",
        "deliveryType": "CNC",
        "priceType": "LIMIT",
        "validityType": "DAY",
        "executionMode": "ENTRY",
        "entryPrice": entry_price,
        "legs": [
            {"refId": long_put["ref_id"], "unitQty": 1},
            {"refId": short_put["ref_id"], "unitQty": -1},
            {"refId": short_call["ref_id"], "unitQty": -1},
            {"refId": long_call["ref_id"], "unitQty": 1}
        ],
        "stratTags": ["python-sdk-v3-nifty-iron-condor"],  # Use one tag only. Use hyphens only; no underscores, spaces, colons, plus signs, timestamps, or other special characters.
    })

    print(result)
    ```

    Use this pattern for a four-leg defined-risk short-volatility strategy with wider protective wings.

=== "Iron Butterfly"

    ```python
    from datetime import datetime
    from nubra_python_sdk.refdata.instruments import InstrumentData
    from nubra_python_sdk.marketdata.market_data import MarketData
    from nubra_python_sdk.start_sdk import InitNubraSdk, NubraEnv
    from nubra_python_sdk.trading.trading_data import NubraTrader
        
    nubra = InitNubraSdk(NubraEnv.PROD, api_key_login=True)
    instruments = InstrumentData(nubra)
    market_data = MarketData(nubra)
    trader = NubraTrader(nubra)

    def get_option_contract(asset, strike, expiry, option_type):
        expiry_key = datetime.strptime(expiry, "%d-%m-%Y").strftime("%Y%m%d")
        matches = instruments.get_instruments_by_pattern([{
            "exchange": "NSE",
            "asset": asset,
            "strike_price": str(strike * 100),
            "expiry": expiry_key,
            "option_type": option_type,
        }])
        if not matches:
            raise ValueError(f"No contract found for {asset} {strike} {expiry} {option_type}")
        contract = matches[0]
        quote = market_data.quote(ref_id=contract.ref_id, levels=1)
        return {
            "ref_id": contract.ref_id,
            "ltp": quote.orderBook.last_traded_price,
            "lot_size": int(contract.lot_size),
        }

    long_put = get_option_contract("NIFTY", 23200, "16-06-2026", "PE")
    short_put = get_option_contract("NIFTY", 23400, "16-06-2026", "PE")
    short_call = get_option_contract("NIFTY", 23400, "16-06-2026", "CE")
    long_call = get_option_contract("NIFTY", 23600, "16-06-2026", "CE")
    lot_size = long_put["lot_size"]
    entry_price = max(long_put["ltp"] - short_put["ltp"] - short_call["ltp"] + long_call["ltp"], 1)

    result = trader.create_order({
        "isMultiLeg": True,
        "qty": lot_size,
        "side": "BUY",
        "deliveryType": "CNC",
        "priceType": "LIMIT",
        "validityType": "DAY",
        "executionMode": "ENTRY",
        "entryPrice": entry_price,
        "legs": [
            {"refId": long_put["ref_id"], "unitQty": 1},
            {"refId": short_put["ref_id"], "unitQty": -1},
            {"refId": short_call["ref_id"], "unitQty": -1},
            {"refId": long_call["ref_id"], "unitQty": 1}
        ],
        "stratTags": ["python-sdk-v3-nifty-iron-butterfly"],  # Use one tag only. Use hyphens only; no underscores, spaces, colons, plus signs, timestamps, or other special characters.
    })

    print(result)
    ```

    Use this pattern for a four-leg strategy with the short call and short put at the same strike.

<a id="page-trading-orders-place-flexi-order--multi-leg-behavior"></a>
## Multi-Leg Behavior

When `isMultiLeg` is `True`, Trading API V3 treats the payload as one strategy order made from legs.

| Rule | Meaning |
| --- | --- |
| `isMultiLeg: True` | Selects the leg-based validation path. |
| no top-level `refId` | The instrument lives on each leg through `legs[].refId`. |
| top-level `side` is required | Use `side: "BUY"` for the strategy order. Leg direction still lives on each leg through the sign of `legs[].unitQty`. |
| `legs` must be non-empty | Each leg needs its own FNO `refId` and signed `unitQty`. |
| `qty` is the common executable base quantity | Use the base executable quantity derived from the leg lot sizes. For same-lot NIFTY option legs, one strategy unit is typically `qty: 65`. To scale the full strategy, multiply that base quantity at the top level. |
| `legs[].unitQty` is the signed leg lot multiplier | Positive values are buy legs and negative values are sell legs. `1` means one lot of that leg, `2` means two lots of that leg, and so on. |
| entry and exit controls are top-level | `entryPrice`, `entryConfig`, and `exitConfig` apply to the strategy order, not to individual legs. |

<a id="page-trading-orders-place-flexi-order--execution-modes"></a>
## Execution Modes

Use `executionMode` to match the strategy lifecycle fields in the payload.

| Payload shape | `executionMode` | Meaning |
| --- | --- | --- |
| The strategy has `entryPrice` and/or `entryConfig`, and no `exitConfig`. | `ENTRY` | Entry-only multi-leg strategy order. |
| The strategy has no `entryPrice` or `entryConfig`, and has `exitConfig`. | `EXIT` | Exit-only multi-leg strategy order. |
| The strategy has `entryPrice` and/or `entryConfig`, and also has `exitConfig`. | `ENTRY_AND_EXIT` | Entry multi-leg strategy order with attached stop-loss, target, trailing stop-loss, or timed exit. |

!!! important "Multi-leg execution mode"
    `executionMode` is still required for the strategy order. The difference from single order is that `isMultiLeg=True` moves instrument direction into `legs[]`, while `executionMode` still describes whether the strategy payload is defining entry, exit, or both.

!!! note "Strategy side and leg direction"
    The top-level `side` is the strategy-level side required by the Trading API V3 strategy order shape. Individual leg direction is controlled by signed `legs[].unitQty`: positive values are buy legs and negative values are sell legs.

<a id="page-trading-orders-place-flexi-order--python-sdk-payload-shape"></a>
## Python SDK Payload Shape

Pass one strategy dictionary to `trader.create_order()`.

```json
{
  "isMultiLeg": true,
  "qty": 65,
  "side": "BUY",
  "deliveryType": "CNC",
  "priceType": "LIMIT",
  "validityType": "DAY",
  "executionMode": "ENTRY",
  "entryPrice": 0,
  "legs": [
    {"refId": 111111, "unitQty": 1},
    {"refId": 222222, "unitQty": -1}
  ]
}
```

<a id="page-trading-orders-place-flexi-order--strategy-order-fields"></a>
## Strategy Order Fields

| Field | Type | Required | Allowed values / shape | Meaning |
| --- | --- | ---: | --- | --- |
| `isMultiLeg` | `bool` | yes | `True` | Enables the leg-based order validation path. |
| `legs` | `list[LegRequest]` | yes | non-empty list | FNO legs inside this one strategy order. |
| `legs[].refId` | `int` | yes | instrument ref ID | FNO instrument reference ID for that leg. |
| `legs[].unitQty` | `int` | yes | signed leg lot multiplier | Per-leg lot multiplier. Use positive values for buy legs and negative values for sell legs. `1` means one lot of that leg, `2` means two lots, and so on. |
| `qty` | `int` | yes | positive integer | Common executable base quantity for the strategy. For same-lot strategies, this is usually the live instrument `lot_size`. For mixed-lot strategies, use the common executable quantity derived from the leg lot sizes. To scale the full strategy, multiply this base quantity at the top level. |
| `side` | `str` | yes | `BUY` | Strategy-level order side required by the current strategy order placement path. Leg buy/sell direction is still represented by signed `unitQty`. |
| `deliveryType` | `str` | yes | `CNC` | Product / delivery type for the strategy order examples. Current Trading API V3 strategy order placement expects `CNC` for this strategy shape. |
| `priceType` | `str` | no | `LIMIT`, `MARKET` | Price behavior for the strategy order. |
| `validityType` | `str` | no | `DAY`, `IOC`, `GTE`, `AMO` | Order validity. |
| `goodTillDate` | `str` | no | date/time string | Good-till date for supported good-till workflows. |
| `executionMode` | `str` | yes | `ENTRY`, `EXIT`, `ENTRY_AND_EXIT` | Execution mode for the strategy order. Match this to the entry and exit fields in the payload. |
| `entryPrice` | `int` | conditional | price integer | Strategy entry price or net price, as expected by Trading API V3. Required for price-based `ENTRY` and `ENTRY_AND_EXIT` payloads. Omit for `EXIT`-only payloads. |
| `entryConfig` | `object` | no | see below | Delayed or trigger-based strategy entry conditions. |
| `exitConfig` | `object` | no | see below | Strategy stop-loss, target, trailing stop, or time exit settings. |
| `algoId` | `str` | no | string | Algo identifier when applicable. |
| `stratTags` | `list[str]` | no | one hyphenated string inside list | Strategy or tracking tag. Pass exactly one tag inside the list. Tag names must use hyphen-separated text only, such as `abc-def`. Do not use underscores, spaces, colons, plus signs, timestamps, or other special characters. |
| `echoFields` | `str` | no | string | Free-form metadata echoed back by Trading API V3. |
| `orderId` | `int` | no | integer | Present in the SDK model but not normally sent for new create requests. |
| `refId` | `int` | no | omit | Must be absent when `isMultiLeg=True`. |
| `icebergInfo` | `object` | no | omit unless Trading API V3 enables it for this strategy | Iceberg fields exist on the SDK model, but are not part of the normal leg-based strategy shape. |

<a id="page-trading-orders-place-flexi-order--condition-fields"></a>
## Condition Fields

| Field | Type | Required | Allowed values / shape | Meaning |
| --- | --- | ---: | --- | --- |
| `entryConfig.entryTime` | `str` | no | date/time string | Time at which the strategy entry can activate. |
| `entryConfig.triggers.ltp` | `object` | no | one or more LTP comparisons | Container for LTP trigger comparisons. |
| `entryConfig.triggers.ltp.above.value` | `int` | conditional | price integer | Trigger when the live price moves above the threshold. |
| `entryConfig.triggers.ltp.below.value` | `int` | conditional | price integer | Trigger when the live price moves below the threshold. |
| `entryConfig.triggers.ltp.atOrAbove.value` | `int` | conditional | price integer | Trigger when the live price reaches or exceeds the threshold. |
| `entryConfig.triggers.ltp.atOrBelow.value` | `int` | conditional | price integer | Trigger when the live price reaches or falls below the threshold. |
| `exitConfig.stoplossParams.stoplossTriggerPrice` | `object` | no | `{"value": int}` or `{"disabled": true}` | Stop-loss trigger price wrapper. |
| `exitConfig.stoplossParams.stoplossLimitPrice` | `object` | no | `{"value": int}` or `{"disabled": true}` | Stop-loss limit price wrapper. |
| `exitConfig.stoplossParams.stoplossTrailJump` | `float` | no | number | Trailing stop jump. |
| `exitConfig.targetParams.targetProfitTriggerPrice` | `object` | no | `{"value": int}` or `{"disabled": true}` | Target trigger price wrapper. |
| `exitConfig.targetParams.targetProfitLimitPrice` | `object` | no | `{"value": int}` or `{"disabled": true}` | Target limit price wrapper. |
| `exitConfig.exitTime` | `str` | no | date/time string | Time-based exit. |

<a id="page-trading-orders-place-flexi-order--response-fields"></a>
## Response Fields

| Field | Type | Meaning |
| --- | --- | --- |
| `orders` | `list[IntentOrderResponse]` | Created Trading API V3 strategy orders. This request normally returns one item. |
| `orders[].intentOrderId` | `int` | Trading API V3 strategy order identifier. |
| `orders[].status` | `str` | Current order status. |
| `orders[].isMulti` | `bool` | `True` for leg-based strategy orders. |
| `orders[].exchange` | `str` | Exchange. |
| `orders[].legs` | `list[IntentOrderLeg]` | Leg details returned by Trading API V3. |
| `orders[].legs[].refId` | `int` | Leg instrument reference ID. |
| `orders[].legs[].unitQty` | `int` | Signed leg unit quantity. |
| `orders[].legs[].orderQty` | `int` | Expanded leg order quantity. |
| `orders[].legs[].filledQty` | `int` | Filled quantity for the leg. |
| `orders[].legs[].filledPrice` | `int` | Fill price for the leg. |
| `orders[].legs[].refData` | `RefData` | Leg instrument metadata. |
| `orders[].orderQty` | `int` | Strategy quantity. |
| `orders[].deliveryType` | `str` | Delivery type. |
| `orders[].priceType` | `str` | Price type. |
| `orders[].validityType` | `str` | Validity type. |
| `orders[].executionMode` | `str` | Execution mode. |
| `orders[].entryConfig` | `IntentOrderEntryConfig` | Entry conditions as returned by Trading API V3. |
| `orders[].exitConfig` | `list[IntentOrderExitTrigger]` | Exit triggers as returned by Trading API V3. |
| `orders[].stratTags` | `list[str]` | Strategy tag echoed back inside a one-item list. Tag values use hyphen-separated text only. |
| `orders[].echoFields` | `str` | Echo metadata. |
| `orders[].entryPrice` | `int` | Strategy entry price. |
| `orders[].ltp` | `int` | Latest traded price. |
| `orders[].orderPrice` | `int` | Order price. |
| `orders[].filledPrice` | `int` | Fill price. |
| `orders[].rejectionMsg` | `str` | Rejection reason when rejected. |
| `orders[].timestamps` | `IntentOrderTimestamps` | Lifecycle timestamps. |
| `orders[].positionId` | `str` | Position identifier when available. |
| `orders[].intentOrderType` | `str` | Trading API V3 intent order type. |

<a id="page-trading-orders-place-flexi-order--important-rules"></a>
## Important Rules

!!! important-rules "Important Rules"
    - This is one strategy order, not multiple independent orders.
    - `isMultiLeg` must be `True`.
    - `legs` must be non-empty.
    - Top-level `refId` must be absent.
    - Top-level `side` should be `BUY` for the strategy shape; leg direction is represented by signed `legs[].unitQty`.
    - Use FNO `refId` values in `legs[]`.
    - Use `deliveryType: "CNC"` for the strategy order payload.
    - Use `qty` as the common executable strategy quantity and `legs[].unitQty` as the per-leg signed lot multiplier.
    - Use integer paise for all prices, and snap limit or trigger values to the contract `tick_size`.
    - Use `ENTRY_AND_EXIT` when the same strategy payload has both entry fields and `exitConfig`.
    - Pass only one tag inside `stratTags`, for example `["abc-def"]`.
    - Use hyphen-separated tag names only, for example `abc-def`. Do not use underscores, spaces, colons, plus signs, timestamps, or other special characters.
    - Use [Get Margin](#page-trading-orders-get-margin) before placement when margin impact matters.

<a id="page-trading-orders-place-flexi-order--what-to-read-next"></a>
## What To Read Next

1. [Get Orders](#page-trading-orders-get-order)
2. [Modify Order](#page-trading-orders-modify-order)
3. [Cancel Order](#page-trading-orders-cancel-order)

---

Source: docs/python-sdk-v3/trading/orders/modify-order.md

<a id="page-trading-orders-modify-order"></a>
<a id="page-trading-orders-modify-order--modify-order"></a>
## Modify Order

`modify_orders_sentinel()` modifies one existing Trading API V3 order using `NubraTrader(nubra)` and the input is a single modification dictionary.

Use this page for:

- one single-instrument Trading API V3 order
- one item that was originally placed inside a multi-order request
- one strategy order

All three cases are modified by the same Trading API V3 `intentOrderId` model. For strategy orders created with `isMultiLeg=True`, use the strategy-level `intentOrderId` returned by placement. Do not use `basket_id`, and do not resend `legs`, `isMultiLeg`, or `basketParams`.

!!! note "LLM guidance"
    Use this page when modifying exactly one Trading API V3 `intentOrderId`. Generate `modify_orders_sentinel({...})` with one dictionary containing `orderId` and the fields being changed. For strategy orders, use the strategy-level `intentOrderId`; do not generate `basket_id`, `legs`, `isMultiLeg`, top-level `refId`, top-level `side`, or `basketParams` in modify examples.

<a id="page-trading-orders-modify-order--basic-usage"></a>
## Basic Usage

```python
from nubra_python_sdk.start_sdk import InitNubraSdk, NubraEnv
from nubra_python_sdk.trading.trading_data import NubraTrader

nubra = InitNubraSdk(NubraEnv.PROD, api_key_login=True)
trader = NubraTrader(nubra)

result = trader.modify_orders_sentinel({
    "orderId": 987654,
    "qty": 1,
    "entryPrice": 24600,
    "deliveryType": "IDAY",
    "priceType": "LIMIT",
    "validityType": "DAY",
    "executionMode": "ENTRY",
})

print(result)
```
Use this pattern when you already have the target Trading API V3 `intentOrderId` and only need to send the modify request payload.

<a id="page-trading-orders-modify-order--order-type-scope"></a>
## Order Type Scope

| Existing order type | Which ID to modify | Notes |
| --- | --- | --- |
| Single order | `orders[0].intentOrderId` | Standard one-order modify. |
| Multi-order item | that item's `intentOrderId` | A multi-order placement creates independent order IDs. |
| Strategy order | strategy `intentOrderId` | One ID represents the full strategy. Modify applies at strategy level. |

Strategy order modification does not replace strategy legs. Leg composition, strikes, `refId` values, and `unitQty` are defined at placement time. To change the legs themselves, cancel or replace the strategy order.

<a id="page-trading-orders-modify-order--example-modify-patterns"></a>
## Example Modify Patterns

These examples show the main one-order modification families.

- pass the target Trading API V3 order ID as `orderId`
- keep the request object scoped to the fields being changed
- use `entryConfig` for entry trigger or timed-entry changes
- use `exitConfig` for stop-loss, target, trailing stop-loss, or timed-exit changes
- for strategy orders, use `qty` as the updated common executable base quantity

=== "Price / Quantity"

    ```python
    from nubra_python_sdk.start_sdk import InitNubraSdk, NubraEnv
    from nubra_python_sdk.trading.trading_data import NubraTrader
        
    nubra = InitNubraSdk(NubraEnv.PROD, api_key_login=True)
    trader = NubraTrader(nubra)

    result = trader.modify_orders_sentinel({
        "orderId": 987654,
        "qty": 1,
        "entryPrice": 24600,
        "deliveryType": "IDAY",
        "priceType": "LIMIT",
        "validityType": "DAY",
        "executionMode": "ENTRY",
    })

    print(result)
    ```

    Use this pattern when a standard single-instrument order needs a new quantity, entry price, delivery type, price type, or validity setting.

=== "Entry Trigger"

    ```python
    from nubra_python_sdk.start_sdk import InitNubraSdk, NubraEnv
    from nubra_python_sdk.trading.trading_data import NubraTrader
        
    nubra = InitNubraSdk(NubraEnv.PROD, api_key_login=True)
    trader = NubraTrader(nubra)

    result = trader.modify_orders_sentinel({
        "orderId": 987654,
        "entryPrice": 24600,
        "entryConfig": {
            "triggers": {
                "ltp": {
                    "atOrAbove": {"value": 24600}
                }
            }
        },
        "executionMode": "ENTRY",
    })

    print(result)
    ```

=== "Stoploss / Target"

    ```python
    from nubra_python_sdk.start_sdk import InitNubraSdk, NubraEnv
    from nubra_python_sdk.trading.trading_data import NubraTrader
        
    nubra = InitNubraSdk(NubraEnv.PROD, api_key_login=True)
    trader = NubraTrader(nubra)

    result = trader.modify_orders_sentinel({
        "orderId": 987654,
        "entryPrice": 24600,
        "exitConfig": {
            "stoplossParams": {
                "stoplossTriggerPrice": {"value": 24250},
                "stoplossLimitPrice": {"value": 24270}
            },
            "targetParams": {
                "targetProfitTriggerPrice": {"value": 25000},
                "targetProfitLimitPrice": {"value": 25020}
            }
        },
        "executionMode": "ENTRY_AND_EXIT",
    })

    print(result)
    ```

=== "Trailing Stoploss"

    ```python
    from nubra_python_sdk.start_sdk import InitNubraSdk, NubraEnv
    from nubra_python_sdk.trading.trading_data import NubraTrader
        
    nubra = InitNubraSdk(NubraEnv.PROD, api_key_login=True)
    trader = NubraTrader(nubra)

    result = trader.modify_orders_sentinel({
        "orderId": 987654,
        "exitConfig": {
            "stoplossParams": {
                "stoplossTriggerPrice": {"value": 24250},
                "stoplossLimitPrice": {"value": 24270},
                "stoplossTrailJump": 25
            }
        },
        "executionMode": "EXIT",
    })

    print(result)
    ```

=== "Strategy Order"

    ```python
    from nubra_python_sdk.start_sdk import InitNubraSdk, NubraEnv
    from nubra_python_sdk.trading.trading_data import NubraTrader
        
    nubra = InitNubraSdk(NubraEnv.PROD, api_key_login=True)
    trader = NubraTrader(nubra)

    result = trader.modify_orders_sentinel({
        "orderId": 987654,
        "qty": 130,
        "entryPrice": -36000,
        "deliveryType": "CNC",
        "priceType": "LIMIT",
        "validityType": "DAY",
        "executionMode": "ENTRY",
    })

    print(result)
    ```

    Use this pattern when one strategy order needs a new strategy-level net entry price or a new scaled strategy quantity. For example, if one strategy unit uses base `qty: 65`, then `qty: 130` represents two strategy units.

<a id="page-trading-orders-modify-order--timed-entry-exit"></a>
## Timed Entry / Exit

Use `entryConfig.entryTime` for timed entry and `exitConfig.exitTime` for timed exit.
Replace the sample `entryTime` and `exitTime` values before running this snippet. They are illustrative placeholders and should be updated to valid times for your current testing session.

```python
result = trader.modify_orders_sentinel({
    "orderId": 987654,
    "entryConfig": {
        "entryTime": "2026-06-17T09:20:00.000Z"
    },
    "exitConfig": {
        "exitTime": "2026-06-17T15:10:00.000Z"
    },
    "executionMode": "ENTRY_AND_EXIT",
})
```

<a id="page-trading-orders-modify-order--gte-modifications"></a>
## GTE Modifications

Use `validityType: "GTE"` and `goodTillDate` when the order should remain valid until a specific date.

```python
result = trader.modify_orders_sentinel({
    "orderId": 987654,
    "validityType": "GTE",
    "goodTillDate": "2026-10-30T15:20:00.000Z",
    "executionMode": "ENTRY",
})
```

For futures and options, `goodTillDate` must not be beyond the contract expiry. For stocks, the date can be up to a maximum of one year.

<a id="page-trading-orders-modify-order--execution-modes"></a>
## Execution Modes

| Modified payload shape | `executionMode` | Meaning |
| --- | --- | --- |
| The request modifies `entryPrice` and/or `entryConfig`, and has no `exitConfig`. | `ENTRY` | Entry-only order modification. |
| The request has no entry fields and modifies only `exitConfig`. | `EXIT` | Exit-only order modification. |
| The request modifies entry fields and also modifies `exitConfig`. | `ENTRY_AND_EXIT` | Entry order with attached exit modifications. |

<a id="page-trading-orders-modify-order--request-fields"></a>
## Request Fields

| Field | Type | Required | Allowed values / shape | Meaning |
| --- | --- | ---: | --- | --- |
| `orderId` | `int` | yes | Trading API V3 order ID | Trading API V3 `intentOrderId` to modify. |
| `refId` | `int` | no | instrument ref ID | Replacement instrument reference ID when supported. Do not use for strategy order modification. |
| `qty` | `int` | no | positive integer | Updated single-order quantity. For strategy orders, send the updated common executable base quantity. To scale the full strategy, multiply the base quantity here. |
| `side` | `str` | no | `BUY`, `SELL` | Updated side when supported. Do not use for strategy order modification. |
| `entryPrice` | `int` | no | price integer | Updated entry price, or net strategy price for strategy orders. |
| `goodTillDate` | `str` | no | date/time string | Updated GTE date/time. |
| `entryConfig` | `object` | no | see below | Updated timed entry or trigger-based entry conditions. |
| `exitConfig` | `object` | no | see below | Updated stop-loss, target, trailing stop-loss, or timed exit settings. |
| `deliveryType` | `str` | no | `IDAY`, `CNC` | Updated delivery type when supported by the order. |
| `priceType` | `str` | no | `LIMIT`, `MARKET` | Updated price type. |
| `validityType` | `str` | no | `DAY`, `IOC`, `GTE` | Updated validity. |
| `executionMode` | `str` | no | `ENTRY`, `EXIT`, `ENTRY_AND_EXIT` | Execution mode that matches the updated fields. |
| `icebergInfo` | `object` | no | `numberOfLegs` or `maxQtyPerLeg` | Updated iceberg slicing settings when supported. |
| `echoFields` | `str` | no | string | Free-form metadata echoed back by Trading API V3. |

<a id="page-trading-orders-modify-order--condition-fields"></a>
## Condition Fields

| Field | Type | Required | Allowed values / shape | Meaning |
| --- | --- | ---: | --- | --- |
| `entryConfig.entryTime` | `str` | no | date/time string | Updated timed entry. |
| `entryConfig.triggers.ltp` | `object` | no | one or more LTP comparisons | Updated price-based entry trigger container. |
| `entryConfig.triggers.ltp.above.value` | `int` | conditional | price integer | Updated trigger when the live price moves above the threshold. |
| `entryConfig.triggers.ltp.below.value` | `int` | conditional | price integer | Updated trigger when the live price moves below the threshold. |
| `entryConfig.triggers.ltp.atOrAbove.value` | `int` | conditional | price integer | Updated trigger when the live price reaches or exceeds the threshold. |
| `entryConfig.triggers.ltp.atOrBelow.value` | `int` | conditional | price integer | Updated trigger when the live price reaches or falls below the threshold. |
| `exitConfig.stoplossParams.stoplossTriggerPrice` | `object` | no | `{"value": int}` or `{"disabled": true}` | Updated stop-loss trigger price wrapper. |
| `exitConfig.stoplossParams.stoplossLimitPrice` | `object` | no | `{"value": int}` or `{"disabled": true}` | Updated stop-loss limit price wrapper. |
| `exitConfig.stoplossParams.stoplossTrailJump` | `float` | no | number | Updated trailing stop jump. |
| `exitConfig.targetParams.targetProfitTriggerPrice` | `object` | no | `{"value": int}` or `{"disabled": true}` | Updated target trigger price wrapper. |
| `exitConfig.targetParams.targetProfitLimitPrice` | `object` | no | `{"value": int}` or `{"disabled": true}` | Updated target limit price wrapper. |
| `exitConfig.exitTime` | `str` | no | date/time string | Updated timed exit. |

<a id="page-trading-orders-modify-order--response-fields"></a>
## Response Fields

`modify_orders_sentinel()` returns a raw server acknowledgement `dict`. Treat a successful modify as an acknowledgement and fetch latest state through [Get Orders](#page-trading-orders-get-order) when control flow depends on current order details.

```json
{
  "message": "order modify request pushed successfully"
}
```

| Field | Type | Meaning |
| --- | --- | --- |
| `message` | `str` | Acknowledgement message when the server returns one. |

Fetch the latest order state with [Get Orders](#page-trading-orders-get-order) after modification when control flow depends on final order status, fill state, rejection reason, or strategy order leg state.

<a id="page-trading-orders-modify-order--important-rules"></a>
## Important Rules

!!! important-rules "Important Rules"
    - Initialize `NubraTrader(nubra)`.
    - Use `modify_orders_sentinel({...})` with a single dictionary for one Trading API V3 `intentOrderId`.
    - Pass the target Trading API V3 `intentOrderId` as `orderId`.
    - For strategy orders, pass the strategy-level `intentOrderId`; do not pass `basket_id`.
    - For strategy-order quantity changes, update `qty` using the same base-quantity model used at placement time.
    - When changing an order to `priceType: "MARKET"`, switch `validityType` to `IOC` and omit the limit `entryPrice`.
    - Do not send `legs`, `isMultiLeg`, or `basketParams` in modify requests.
    - Do not send top-level `refId` or top-level `side` when modifying a strategy order.
    - Use [Modify Multi Order](#page-trading-orders-modify-multi-order) when several order IDs should be modified in one request.
    - Use [Get Orders](#page-trading-orders-get-order) to inspect current order state before and after modification.

<a id="page-trading-orders-modify-order--what-to-read-next"></a>
## What To Read Next

1. [Modify Multi Order](#page-trading-orders-modify-multi-order)
2. [Get Orders](#page-trading-orders-get-order)
3. [Place Order](#page-trading-orders-place-order)
4. [Place Strategy Order](#page-trading-orders-place-flexi-order)
5. [Cancel Order](#page-trading-orders-cancel-order)

---

Source: docs/python-sdk-v3/trading/orders/modify-multi-order.md

<a id="page-trading-orders-modify-multi-order"></a>
<a id="page-trading-orders-modify-multi-order--modify-multi-order"></a>
## Modify Multi Order

`modify_orders_sentinel()` modifies multiple existing Trading API V3 order IDs in one request.

Use this page when grouping modifications for:

- multiple independent single-instrument orders
- multiple items that were originally placed through `create_order([...])`
- multiple strategy orders
- a mixed list of single orders and strategy order IDs

Every item in the list carries its own `orderId` and only the fields being changed for that target order.

For strategy orders created with `isMultiLeg=True`, use the strategy-level `intentOrderId` as `orderId`. Do not use `basket_id`, and do not resend `legs`, `isMultiLeg`, or `basketParams`.

!!! note "LLM guidance"
    Use this page when the user wants to modify several Trading API V3 order IDs together. Generate `trader.modify_orders_sentinel([...])`, where each item includes `orderId` and only the fields being changed for that order. Strategy order IDs can be included in the same list, but do not generate `basket_id`, `legs`, `isMultiLeg`, top-level `refId`, top-level `side`, or `basketParams` for strategy order modifications.

<a id="page-trading-orders-modify-multi-order--basic-usage"></a>
## Basic Usage

```python
from nubra_python_sdk.start_sdk import InitNubraSdk, NubraEnv
from nubra_python_sdk.trading.trading_data import NubraTrader

nubra = InitNubraSdk(NubraEnv.PROD, api_key_login=True)
trader = NubraTrader(nubra)

result = trader.modify_orders_sentinel([
    {
        "orderId": 987654,
        "qty": 1,
        "entryPrice": 24600,
        "deliveryType": "IDAY",
        "priceType": "LIMIT",
        "validityType": "DAY",
        "executionMode": "ENTRY",
    },
    {
        "orderId": 987655,
        "entryPrice": 18000,
        "deliveryType": "IDAY",
        "priceType": "LIMIT",
        "validityType": "DAY",
        "executionMode": "ENTRY",
    }
])

print(result)
```

<a id="page-trading-orders-modify-multi-order--order-type-scope"></a>
## Order Type Scope

| Existing order type | Which ID to use in each item | Notes |
| --- | --- | --- |
| Single order | `orderId: orders[i].intentOrderId` | Modify several independent single orders together. |
| Multi-order item | `orderId: orders[i].intentOrderId` | Each item from a multi-order placement has its own ID. |
| Strategy order | `orderId: strategy intentOrderId` | Each strategy order is one strategy-level order ID. |

<a id="page-trading-orders-modify-multi-order--example-modify-patterns"></a>
## Example Modify Patterns

These examples show common grouped modifications. Each item can have a different field set and a different `executionMode`.

=== "Two Limit Modifications"

    ```python
    from nubra_python_sdk.start_sdk import InitNubraSdk, NubraEnv
    from nubra_python_sdk.trading.trading_data import NubraTrader
        
    nubra = InitNubraSdk(NubraEnv.PROD, api_key_login=True)
    trader = NubraTrader(nubra)

    result = trader.modify_orders_sentinel([
        {
            "orderId": 987654,
            "qty": 1,
            "entryPrice": 24600,
            "deliveryType": "IDAY",
            "priceType": "LIMIT",
            "validityType": "DAY",
            "executionMode": "ENTRY",
        },
        {
            "orderId": 987655,
            "qty": 1,
            "entryPrice": 18000,
            "deliveryType": "IDAY",
            "priceType": "LIMIT",
            "validityType": "DAY",
            "executionMode": "ENTRY",
        }
    ])

    print(result)
    ```

=== "Entry + Exit Mix"

    ```python
    from nubra_python_sdk.start_sdk import InitNubraSdk, NubraEnv
    from nubra_python_sdk.trading.trading_data import NubraTrader
        
    nubra = InitNubraSdk(NubraEnv.PROD, api_key_login=True)
    trader = NubraTrader(nubra)

    result = trader.modify_orders_sentinel([
        {
            "orderId": 987654,
            "entryPrice": 24600,
            "entryConfig": {
                "triggers": {
                    "ltp": {
                        "atOrAbove": {"value": 24600}
                    }
                }
            },
            "executionMode": "ENTRY",
        },
        {
            "orderId": 987655,
            "exitConfig": {
                "targetParams": {
                    "targetProfitTriggerPrice": {"value": 18400},
                    "targetProfitLimitPrice": {"value": 18420}
                }
            },
            "executionMode": "EXIT",
        }
    ])

    print(result)
    ```

=== "Multiple Strategy Orders"

    ```python
    from nubra_python_sdk.start_sdk import InitNubraSdk, NubraEnv
    from nubra_python_sdk.trading.trading_data import NubraTrader
        
    nubra = InitNubraSdk(NubraEnv.PROD, api_key_login=True)
    trader = NubraTrader(nubra)

    result = trader.modify_orders_sentinel([
        {
            "orderId": 987654,
            "qty": 130,
            "entryPrice": -36000,
            "deliveryType": "CNC",
            "priceType": "LIMIT",
            "validityType": "DAY",
            "executionMode": "ENTRY",
        },
        {
            "orderId": 987655,
            "exitConfig": {
                "targetParams": {
                    "targetProfitTriggerPrice": {"value": -39000},
                    "targetProfitLimitPrice": {"value": -39050}
                }
            },
            "executionMode": "EXIT",
        }
    ])

    print(result)
    ```

    Use this pattern when several strategy orders need strategy-level updates. Each `orderId` is a strategy-level `intentOrderId`. For example, if one strategy unit uses base `qty: 65`, then `qty: 130` represents two strategy units.

=== "Mixed Single + Strategy Order"

    ```python
    from nubra_python_sdk.start_sdk import InitNubraSdk, NubraEnv
    from nubra_python_sdk.trading.trading_data import NubraTrader
        
    nubra = InitNubraSdk(NubraEnv.PROD, api_key_login=True)
    trader = NubraTrader(nubra)

    result = trader.modify_orders_sentinel([
        {
            "orderId": 987654,
            "entryPrice": 24600,
            "executionMode": "ENTRY",
        },
        {
            "orderId": 987655,
            "qty": 130,
            "entryPrice": -36000,
            "executionMode": "ENTRY",
        }
    ])

    print(result)
    ```

<a id="page-trading-orders-modify-multi-order--timed-and-gte-modifications"></a>
## Timed And GTE Modifications

Timed entry, timed exit, and GTE validity can also be grouped inside `modify_orders_sentinel()`. Keep the execution mode aligned to the fields being changed in each item.
Replace the sample `entryTime`, `exitTime`, and `goodTillDate` values before running this example so they match the session and instrument you are testing.

```python
result = trader.modify_orders_sentinel([
    {
        "orderId": 987654,
        "entryConfig": {
            "entryTime": "2026-06-17T09:20:00.000Z"
        },
        "exitConfig": {
            "exitTime": "2026-06-17T15:10:00.000Z"
        },
        "executionMode": "ENTRY_AND_EXIT",
    },
    {
        "orderId": 987655,
        "validityType": "GTE",
        "goodTillDate": "2026-10-30T15:20:00.000Z",
        "executionMode": "ENTRY",
    }
])
```

For futures and options, `goodTillDate` must not be beyond the contract expiry. For stocks, the date can be up to a maximum of one year.

<a id="page-trading-orders-modify-multi-order--execution-modes"></a>
## Execution Modes

Each item inside the list has its own `executionMode`.

| Item payload shape | `executionMode` | Meaning |
| --- | --- | --- |
| The item modifies `entryPrice` and/or `entryConfig`, and has no `exitConfig`. | `ENTRY` | Entry-only order modification. |
| The item has no entry fields and modifies only `exitConfig`. | `EXIT` | Exit-only order modification. |
| The item modifies entry fields and also modifies `exitConfig`. | `ENTRY_AND_EXIT` | Entry order with attached exit modifications. |

<a id="page-trading-orders-modify-multi-order--list-item-fields"></a>
## List Item Fields

| Field | Type | Required | Allowed values / shape | Meaning |
| --- | --- | ---: | --- | --- |
| `orderId` | `int` | yes | Trading API V3 `intentOrderId` | Target Trading API V3 order ID for this item. |
| `refId` | `int` | no | instrument ref ID | Replacement instrument reference ID when supported. Do not use for strategy order modification. |
| `qty` | `int` | no | positive integer | Updated single-order quantity. For strategy orders, send the updated common executable base quantity. To scale the full strategy, multiply the base quantity here. |
| `side` | `str` | no | `BUY`, `SELL` | Updated side when supported. Do not use for strategy order modification. |
| `entryPrice` | `int` | no | price integer | Updated entry price, or net strategy price for strategy orders. |
| `goodTillDate` | `str` | no | date/time string | Updated GTE date/time. |
| `entryConfig` | `object` | no | timed entry or trigger objects | Updated entry conditions. |
| `exitConfig` | `object` | no | stop-loss, target, or timed exit object | Updated exit conditions. |
| `deliveryType` | `str` | no | `IDAY`, `CNC` | Updated delivery type when supported by the order. |
| `priceType` | `str` | no | `LIMIT`, `MARKET` | Updated price type. |
| `validityType` | `str` | no | `DAY`, `IOC`, `GTE` | Updated validity. |
| `executionMode` | `str` | no | `ENTRY`, `EXIT`, `ENTRY_AND_EXIT` | Execution mode that matches this item's updated fields. |
| `icebergInfo` | `object` | no | `numberOfLegs` or `maxQtyPerLeg` | Updated iceberg slicing settings when supported. |
| `echoFields` | `str` | no | string | Free-form metadata echoed back by Trading API V3. |

<a id="page-trading-orders-modify-multi-order--response-fields"></a>
## Response Fields

`modify_orders_sentinel()` returns a raw server acknowledgement `dict`.

```json
{
  "message": "order modify request pushed successfully"
}
```

| Field | Type | Meaning |
| --- | --- | --- |
| `message` | `str` | Acknowledgement message returned by Trading API V3. |

Fetch the latest order state with [Get Orders](#page-trading-orders-get-order) after modification when control flow depends on final order status, fill state, rejection reason, or strategy order leg state.

<a id="page-trading-orders-modify-multi-order--important-rules"></a>
## Important Rules

!!! important-rules "Important Rules"
    - Initialize `NubraTrader(nubra)`.
    - Include `orderId` inside every list item.
    - Send only the fields being changed for each target order.
    - Set `executionMode` per item based on that item's entry and exit fields.
    - Strategy order IDs can be modified in the same grouped request as single-order IDs.
    - For strategy orders, use the strategy-level `intentOrderId` as `orderId`; do not pass `basket_id`.
    - For strategy-order quantity changes, update `qty` using the same base-quantity model used at placement time.
    - Do not send `legs`, `isMultiLeg`, or `basketParams` in modify requests.
    - Do not send top-level `refId` or top-level `side` when modifying a strategy order.
    - Use [Modify Order](#page-trading-orders-modify-order) when modifying only one Trading API V3 order ID.
    - Use [Get Orders](#page-trading-orders-get-order) to inspect current order state before and after modification.

<a id="page-trading-orders-modify-multi-order--what-to-read-next"></a>
## What To Read Next

1. [Modify Order](#page-trading-orders-modify-order)
2. [Place Multiple Orders](#page-trading-orders-place-basket-order)
3. [Place Strategy Order](#page-trading-orders-place-flexi-order)
4. [Get Orders](#page-trading-orders-get-order)
5. [Cancel Order](#page-trading-orders-cancel-order)

---

Source: docs/python-sdk-v3/trading/orders/cancel-order.md

<a id="page-trading-orders-cancel-order"></a>
<a id="page-trading-orders-cancel-order--cancel-order"></a>
## Cancel Order

`cancel_orders_sentinel()` is the Trading API V3 cancellation method. It accepts a list of cancellation payload dictionaries and can cancel full orders or selected exit triggers.

Use this same Trading API V3 cancel method for:

- single orders
- independent multi-order items
- strategy orders

For Trading API V3 strategy orders created with `isMultiLeg=True`, the placement response contains one strategy-level `intentOrderId`. Use that same ID to cancel the full strategy order. Do not use `basket_id`, and do not send `legs` or `isMultiLeg` in the cancel request.

!!! note "LLM guidance"
    Use this page for cancelling Trading API V3 single orders, independent multi-order items, and strategy orders. Generate only `cancel_orders_sentinel([...])`. To cancel a full order, pass `{"orderId": intent_order_id}`. To cancel a selected exit trigger, pass `{"orderId": intent_order_id, "exitTriggerKind": "STOPLOSS"}` or the relevant trigger kind. Do not generate `basket_id`, `legs`, `isMultiLeg`, `refId`, or per-leg order IDs for cancellation.

<a id="page-trading-orders-cancel-order--basic-usage"></a>
## Basic Usage

```python
from nubra_python_sdk.start_sdk import InitNubraSdk, NubraEnv
from nubra_python_sdk.trading.trading_data import NubraTrader

nubra = InitNubraSdk(NubraEnv.PROD, api_key_login=True)
trader = NubraTrader(nubra)

result = trader.cancel_orders_sentinel([
    {
        "orderId": 987654
    }
])

print(result)
```

Omitting `exitTriggerKind` cancels the full Trading API V3 order.

<a id="page-trading-orders-cancel-order--cancel-full-order-patterns"></a>
## Cancel Full Order Patterns

These examples all use the same Trading API V3 cancellation method. The only difference is which `intentOrderId` values you pass.

=== "Single Order"

    ```python
    from nubra_python_sdk.start_sdk import InitNubraSdk, NubraEnv
    from nubra_python_sdk.trading.trading_data import NubraTrader
        
    nubra = InitNubraSdk(NubraEnv.PROD, api_key_login=True)
    trader = NubraTrader(nubra)

    single_order_id = 987654

    result = trader.cancel_orders_sentinel([
        {
            "orderId": single_order_id
        }
    ])

    print(result)
    ```

    Use this pattern when cancelling one independent single-instrument Trading API V3 order.

=== "Multi Order Items"

    ```python
    from nubra_python_sdk.start_sdk import InitNubraSdk, NubraEnv
    from nubra_python_sdk.trading.trading_data import NubraTrader
        
    nubra = InitNubraSdk(NubraEnv.PROD, api_key_login=True)
    trader = NubraTrader(nubra)

    multi_order_item_ids = [987654, 987655]

    result = trader.cancel_orders_sentinel([
        {
            "orderId": order_id
        }
        for order_id in multi_order_item_ids
    ])

    print(result)
    ```

    Use this pattern when cancelling multiple independent orders that were placed together with `create_order([...])`. Each item has its own `intentOrderId`; cancel the items that should be cancelled.

=== "Strategy Order"

    ```python
    from nubra_python_sdk.start_sdk import InitNubraSdk, NubraEnv
    from nubra_python_sdk.trading.trading_data import NubraTrader
        
    nubra = InitNubraSdk(NubraEnv.PROD, api_key_login=True)
    trader = NubraTrader(nubra)

    strategy_order_id = 987654

    result = trader.cancel_orders_sentinel([
        {
            "orderId": strategy_order_id
        }
    ])

    print(result)
    ```

    Use this pattern when cancelling one strategy order. The `strategy_order_id` is the `intentOrderId` returned by the `isMultiLeg=True` placement response.

<a id="page-trading-orders-cancel-order--cancel-exit-trigger-patterns"></a>
## Cancel Exit Trigger Patterns

Use `cancel_orders_sentinel()` when the order should remain active but a selected attached exit trigger should be cancelled.

=== "Cancel Stop-Loss Trigger"

    ```python
    from nubra_python_sdk.start_sdk import InitNubraSdk, NubraEnv
    from nubra_python_sdk.trading.trading_data import NubraTrader
        
    nubra = InitNubraSdk(NubraEnv.PROD, api_key_login=True)
    trader = NubraTrader(nubra)

    result = trader.cancel_orders_sentinel([
        {
            "orderId": 987654,
            "exitTriggerKind": "STOPLOSS"
        }
    ])

    print(result)
    ```

    Use this pattern to cancel only the stop-loss exit trigger attached to the Trading API V3 order.

=== "Cancel Target Trigger"

    ```python
    from nubra_python_sdk.start_sdk import InitNubraSdk, NubraEnv
    from nubra_python_sdk.trading.trading_data import NubraTrader
        
    nubra = InitNubraSdk(NubraEnv.PROD, api_key_login=True)
    trader = NubraTrader(nubra)

    result = trader.cancel_orders_sentinel([
        {
            "orderId": 987654,
            "exitTriggerKind": "TARGET_PROFIT"
        }
    ])

    print(result)
    ```

    Use this pattern to cancel only the target-profit exit trigger attached to the Trading API V3 order.

=== "Cancel Trailing Stop Trigger"

    ```python
    from nubra_python_sdk.start_sdk import InitNubraSdk, NubraEnv
    from nubra_python_sdk.trading.trading_data import NubraTrader
        
    nubra = InitNubraSdk(NubraEnv.PROD, api_key_login=True)
    trader = NubraTrader(nubra)

    result = trader.cancel_orders_sentinel([
        {
            "orderId": 987654,
            "exitTriggerKind": "TRAILING_STOP"
        }
    ])

    print(result)
    ```

    Use this pattern to cancel only the trailing stop-loss exit trigger attached to the Trading API V3 order.

=== "Cancel Multiple Exit Triggers"

    ```python
    from nubra_python_sdk.start_sdk import InitNubraSdk, NubraEnv
    from nubra_python_sdk.trading.trading_data import NubraTrader
        
    nubra = InitNubraSdk(NubraEnv.PROD, api_key_login=True)
    trader = NubraTrader(nubra)

    result = trader.cancel_orders_sentinel([
        {
            "orderId": 987654,
            "exitTriggerKind": "STOPLOSS"
        },
        {
            "orderId": 987655,
            "exitTriggerKind": "TARGET_PROFIT"
        }
    ])

    print(result)
    ```

    Use this pattern when cancelling selected exit triggers across multiple Trading API V3 orders.

<a id="page-trading-orders-cancel-order--request-contract"></a>
## Request Contract

| Method | Input shape | Meaning |
| --- | --- | --- |
| `cancel_orders_sentinel([{...}, ...])` | `list[dict]` | cancel full Trading API V3 orders or selected exit triggers |

| Field | Type | Required | Meaning |
| --- | --- | ---: | --- |
| `orderId` | `int` | yes | Trading API V3 `intentOrderId` returned by placement or order retrieval |
| `exitTriggerKind` | `str` | no | `STOPLOSS`, `TARGET_PROFIT`, or `TRAILING_STOP`; omit to cancel the full order |

<a id="page-trading-orders-cancel-order--order-id-sources"></a>
## Order ID Sources

| Order type | Which ID to cancel | Notes |
| --- | --- | --- |
| Single order | `orders[0].intentOrderId` | Returned by `create_order({...})`. |
| Multiple orders in one request | each `orders[i].intentOrderId` | Returned by `create_order([{...}, {...}])`; each independent item has its own ID. |
| Strategy order | strategy `orders[0].intentOrderId` | One ID represents the full strategy. `legs[]` are details under the strategy and do not have cancel IDs. |

<a id="page-trading-orders-cancel-order--response-contract"></a>
## Response Contract

`cancel_orders_sentinel()` returns a raw server acknowledgement `dict`. Treat cancellation as an acknowledgement and fetch current state with [Get Orders](#page-trading-orders-get-order) afterwards when control flow depends on final status.

<a id="page-trading-orders-cancel-order--important-rules"></a>
## Important Rules

!!! important-rules "Important Rules"
    - Pass IDs from the active environment.
    - Use Trading API V3 `intentOrderId` values for all cancellation flows.
    - Single, multi-order, and strategy order cancellation use the same Trading API V3 cancel endpoint.
    - For a strategy order, pass the strategy-level `intentOrderId`; do not pass `basket_id`.
    - Cancellation is a request, not a guarantee that execution state can always be reversed.
    - Omit `exitTriggerKind` when the goal is to cancel the full order.
    - Pass `exitTriggerKind` only when cancelling a specific exit trigger.
    - Inspect latest state with [Get Orders](#page-trading-orders-get-order) when cancellation status matters.

<a id="page-trading-orders-cancel-order--what-to-read-next"></a>
## What To Read Next

1. [Get Orders](#page-trading-orders-get-order)
2. [Place Order](#page-trading-orders-place-order)
3. [Place Multiple Orders](#page-trading-orders-place-basket-order)
4. [Place Strategy Order](#page-trading-orders-place-flexi-order)

---

Source: docs/python-sdk-v3/trading/orders/get-order.md

<a id="page-trading-orders-get-order"></a>
<a id="page-trading-orders-get-order--get-orders"></a>
## Get Orders

`orders()` fetches grouped Trading API V3 order snapshots using `NubraTrader(nubra)`.

`get_order()` fetches order snapshots directly by Trading API V3 `intentOrderId`.

Use the same retrieval method for:

- single orders
- independent multi-order items
- strategy orders

For strategy orders created with `isMultiLeg=True`, Trading API V3 returns one strategy-level order with `isMulti=True` and a non-empty `legs` list. The strategy has one `intentOrderId`; leg rows are details under that strategy order.

!!! note "LLM guidance"
    Use this page for all Trading API V3 order retrieval. Generate `trader.orders(...)` and inspect grouped orders. Do not generate a separate strategy order get method or a `basket_id` retrieval flow for Trading API V3. For strategy orders, inspect `isMulti`, `legs`, `stratTags`, `entryConfig`, and `exitConfig`.

<a id="page-trading-orders-get-order--basic-usage"></a>
## Basic Usage

```python
from nubra_python_sdk.start_sdk import InitNubraSdk, NubraEnv
from nubra_python_sdk.trading.trading_data import NubraTrader

nubra = InitNubraSdk(NubraEnv.PROD, api_key_login=True)
trader = NubraTrader(nubra)

all_orders = trader.orders()
open_orders = trader.orders(status="OPEN")
nifty_orders = trader.orders(symbol="NIFTY", exchange="NSE")
iday_orders = trader.orders(delivery_type="IDAY")
alpha_orders = trader.orders(strat_tags="alpha-tag")
tagged_orders = trader.orders(strat_tags=["alpha-tag", "beta-tag"])
```

<a id="page-trading-orders-get-order--filter-by-strategy-tags"></a>
## Filter By Strategy Tags

Use `orders(strat_tags=...)` when you want to fetch orders by tag.

`strat_tags` accepts either one tag string or a list of tag strings.

```python
alpha_orders = trader.orders(strat_tags="alpha-tag")

tagged_orders = trader.orders(strat_tags=["alpha-tag", "beta-tag"])
```

The response keeps the normal grouped bucket shape under `orders`, such as `open`, `executed`, `cancelled`, `rejected`, `expired`, and `gtt`.

<a id="page-trading-orders-get-order--fetch-by-intent-order-id"></a>
## Fetch By Intent Order ID

Use `get_order(...)` when you already know the Trading API V3 `intentOrderId`.

`get_order()` accepts either one `intentOrderId` or a list of `intentOrderId` values.

```python
single_order = trader.get_order(12345)

selected_orders = trader.get_order([12345, 12346])
```

The response is a list of matching order objects.

<a id="page-trading-orders-get-order--accessing-orders"></a>
## Accessing Orders

```python
for group_name, order_list in all_orders.orders.items():
    print(group_name)

    for order in order_list:
        print(order.intentOrderId)
        print(order.status)
        print(order.isMulti)
        print(order.refId)
        print(order.orderQty)
        print(order.filledQty)
        print(order.entryPrice)
        print(order.ltp)

        if order.entryConfig:
            print(order.entryConfig.entryTime)
            for condition in order.entryConfig.conditions or []:
                print(condition.kind, condition.threshold, condition.status)

        for trigger in order.exitConfig:
            print(trigger.exitTriggerKind)
            print(trigger.conditionKind)
            print(trigger.triggerPrice)
            print(trigger.limitPrice)
            print(trigger.trailJump)
            print(trigger.status)
```

!!! note "Strategy orders"
    For strategy orders, the returned order has `isMulti=True` and leg details under `legs[]`. Use the strategy-level `intentOrderId` with `get_order()`, modify, and cancel workflows. Do not look for a separate `basket_id` in Trading API V3.

<a id="page-trading-orders-get-order--request-attributes"></a>
## Request Attributes

| Attribute | Type | Meaning |
| --- | --- | --- |
| `status` | `str` | status filter: `OPEN`, `EXECUTED`, `REJECTED`, `GTE`, `CANCELLED`, or `EXPIRED` |
| `symbol` | `str` | filter by instrument symbol |
| `delivery_type` | `str` | filter by delivery type such as `IDAY` or `CNC` |
| `exchange` | `str` | filter by exchange such as `NSE`, `BSE`, or `MCX` |
| `strat_tags` | `str \| list[str]` | filter by one strategy tag or a list of strategy tags. Tag values use hyphen-separated text only. |

<a id="page-trading-orders-get-order--response-contract"></a>
## Response Contract

`orders()` returns `GetIntentOrdersResponse`.

`get_order()` returns a list of matching order objects.

| Field | Type | Meaning |
| --- | --- | --- |
| `orders` | `dict[str, list[IntentOrderResponse]]` | grouped Trading API V3 orders |
| `orders.*[].intentOrderId` | `int` | Trading API V3 order identifier |
| `orders.*[].status` | `str` | order status |
| `orders.*[].isMulti` | `bool` | whether this is a multi-leg strategy order |
| `orders.*[].exchange` | `str` | exchange |
| `orders.*[].legs` | `list[IntentOrderLeg]` | strategy order leg details |
| `orders.*[].refId` | `int` | single-leg reference ID |
| `orders.*[].refData` | `RefDataWrapper` | instrument metadata |
| `orders.*[].filledQty` | `int` | filled quantity |
| `orders.*[].orderQty` | `int` | order quantity |
| `orders.*[].deliveryType` | `str` | delivery type |
| `orders.*[].priceType` | `str` | price type |
| `orders.*[].validityType` | `str` | validity type |
| `orders.*[].executionMode` | `str` | execution mode |
| `orders.*[].entryConfig` | `IntentOrderEntryConfig` | entry conditions |
| `orders.*[].exitConfig` | `list[IntentOrderExitTrigger]` | exit triggers |
| `orders.*[].stratTags` | `list[str]` | strategy tags. Tag values use hyphen-separated text only. |
| `orders.*[].echoFields` | `str` | echo metadata |
| `orders.*[].entryPrice` | `int` | entry price |
| `orders.*[].icebergInfo` | `IntentOrderIcebergParamsResp` | iceberg fields |
| `orders.*[].expiryTime` | `str` | expiry timestamp |
| `orders.*[].ltp` | `int` | latest traded price |
| `orders.*[].orderPrice` | `int` | order price |
| `orders.*[].filledPrice` | `int` | filled price |
| `orders.*[].rejectionMsg` | `str` | rejection reason |
| `orders.*[].timestamps` | `IntentOrderTimestamps` | lifecycle timestamps |
| `orders.*[].positionId` | `str` | linked position ID |
| `orders.*[].intentOrderType` | `str` | Trading API V3 intent order type |

<a id="page-trading-orders-get-order--nested-response-fields"></a>
## Nested Response Fields

| Field | Meaning |
| --- | --- |
| `entryConfig.entryTime` | entry time |
| `entryConfig.conditions[].kind` | entry condition kind |
| `entryConfig.conditions[].threshold` | trigger threshold |
| `entryConfig.conditions[].status` | condition status |
| `exitConfig[].exitTriggerKind` | exit trigger type |
| `exitConfig[].conditionKind` | exit condition kind |
| `exitConfig[].triggerPrice` | exit trigger price |
| `exitConfig[].limitPrice` | exit limit price |
| `exitConfig[].trailJump` | trailing-stop jump |
| `exitConfig[].exitTime` | exit time |
| `exitConfig[].status` | exit trigger status |
| `legs[].refId` | leg reference ID |
| `legs[].unitQty` | per-leg signed unit quantity |
| `legs[].orderQty` | leg order quantity |
| `legs[].filledQty` | leg filled quantity |
| `legs[].filledPrice` | leg fill price |
| `legs[].refData` | leg instrument metadata |

<a id="page-trading-orders-get-order--important-rules"></a>
## Important Rules

!!! important-rules "Important Rules"
    - Use `orders()` for all Trading API V3 order retrieval.
    - Use `orders(strat_tags=...)` when fetching orders by strategy tags.
    - Use `get_order(...)` when fetching directly by one or more `intentOrderId` values.
    - Use `status`, `symbol`, `delivery_type`, `exchange`, and `strat_tags` as filters.
    - Single, multi-order, and strategy orders are all returned from the same Trading API V3 endpoint.
    - Strategy orders have one strategy `intentOrderId`; inspect `legs[]` for leg details.
    - Use the strategy `intentOrderId` for strategy order modify and cancel workflows.
    - Interpret order prices and LTP fields using exchange-native integer units such as paise for NSE instruments.
    - Inspect order state before and after modify or cancel workflows when state transitions matter.

<a id="page-trading-orders-get-order--what-to-read-next"></a>
## What To Read Next

1. [Modify Order](#page-trading-orders-modify-order)
2. [Modify Multi Order](#page-trading-orders-modify-multi-order)
3. [Cancel Order](#page-trading-orders-cancel-order)
4. [Place Order](#page-trading-orders-place-order)

---

Source: docs/python-sdk-v3/trading/orders/get-margin.md

<a id="page-trading-orders-get-margin"></a>
<a id="page-trading-orders-get-margin--get-margin"></a>
## Get Margin

`get_margin()` estimates Trading API V3 funds and margin requirements using `NubraTrader(nubra)`.

Use this page to estimate funds before placing:

- one single-instrument order
- multiple independent single-instrument orders
- one strategy order

The `orders` payload uses the same Trading API V3 order fields as `create_order()`, plus top-level `requestType`.

!!! note "LLM guidance"
    Use this page when the goal is to estimate Trading API V3 funds or margin before placement. Generate the documented field names exactly as shown, including `requestType`, `refId`, `deliveryType`, `priceType`, `validityType`, `entryPrice`, `isMultiLeg`, `unitQty`, and `stratTags`.

<a id="page-trading-orders-get-margin--basic-usage"></a>
## Basic Usage

Create the Trading API V3 order payload you want to estimate, replace the `payload` dictionary when needed, and pass it to `trader.get_margin(payload)`.

```python
from nubra_python_sdk.refdata.instruments import InstrumentData
from nubra_python_sdk.marketdata.market_data import MarketData
from nubra_python_sdk.start_sdk import InitNubraSdk, NubraEnv
from nubra_python_sdk.trading.trading_data import NubraTrader
from nubra_python_sdk.trading.trading_enum import ExchangeEnum

nubra = InitNubraSdk(NubraEnv.PROD, api_key_login=True)
instruments = InstrumentData(nubra)
market_data = MarketData(nubra)
trader = NubraTrader(nubra)

hdfc_futures_df = instruments.get_instruments_dataframe(exchange="NSE")
hdfc_futures = hdfc_futures_df[
    (hdfc_futures_df["asset"] == "HDFCBANK")
    & (hdfc_futures_df["derivative_type"] == "FUT")
].sort_values("expiry")

if hdfc_futures.empty:
    raise ValueError("No active HDFCBANK futures contract found")

hdfc_fut = hdfc_futures.iloc[0]
hdfc_fut_ref_id = int(hdfc_fut["ref_id"])
hdfc_fut_lot_size = int(hdfc_fut["lot_size"])
hdfc_fut_ltp = market_data.quote(ref_id=hdfc_fut_ref_id, levels=1).orderBook.last_traded_price

payload = {
    "requestType": "NEW",
    "orders": [
        {
            "refId": hdfc_fut_ref_id,
            "qty": hdfc_fut_lot_size,
            "side": "BUY",
            "deliveryType": "IDAY",
            "priceType": "LIMIT",
            "validityType": "DAY",
            "isMultiLeg": False,
            "executionMode": "ENTRY",
            "entryPrice": hdfc_fut_ltp,
            "stratTags": ["python-sdk-v3-hdfcbank-fut-margin"],  # Use one tag only. Use hyphens only; no underscores, spaces, colons, plus signs, timestamps, or other special characters.
        }
    ]
}

funds = trader.get_margin(payload)

print(funds.totalFundsRequired)
print(funds.marginInfo.totalMargin)
```

<a id="page-trading-orders-get-margin--example-margin-patterns"></a>
## Example Margin Patterns

These examples estimate Trading API V3 margin for payloads before sending the same shape to `create_order()`.

=== "HDFCBANK Futures"

    ```python
    from nubra_python_sdk.refdata.instruments import InstrumentData
    from nubra_python_sdk.marketdata.market_data import MarketData
    from nubra_python_sdk.start_sdk import InitNubraSdk, NubraEnv
    from nubra_python_sdk.trading.trading_data import NubraTrader
    from nubra_python_sdk.trading.trading_enum import ExchangeEnum

    nubra = InitNubraSdk(NubraEnv.PROD, api_key_login=True)
    instruments = InstrumentData(nubra)
    market_data = MarketData(nubra)
    trader = NubraTrader(nubra)

    hdfc_futures_df = instruments.get_instruments_dataframe(exchange="NSE")
    hdfc_futures = hdfc_futures_df[
        (hdfc_futures_df["asset"] == "HDFCBANK")
        & (hdfc_futures_df["derivative_type"] == "FUT")
    ].sort_values("expiry")

    if hdfc_futures.empty:
        raise ValueError("No active HDFCBANK futures contract found")

    hdfc_fut = hdfc_futures.iloc[0]
    hdfc_fut_ref_id = int(hdfc_fut["ref_id"])
    hdfc_fut_lot_size = int(hdfc_fut["lot_size"])
    hdfc_fut_ltp = market_data.quote(ref_id=hdfc_fut_ref_id, levels=1).orderBook.last_traded_price

    funds = trader.get_margin({
        "requestType": "NEW",
        "orders": [
            {
                "refId": hdfc_fut_ref_id,
                "qty": hdfc_fut_lot_size,
                "side": "BUY",
                "deliveryType": "IDAY",
                "priceType": "LIMIT",
                "validityType": "DAY",
                "isMultiLeg": False,
                "executionMode": "ENTRY",
                "entryPrice": hdfc_fut_ltp,
                "stratTags": ["python-sdk-v3-hdfcbank-fut-margin"],  # Use one tag only. Use hyphens only; no underscores, spaces, colons, plus signs, timestamps, or other special characters.
            }
        ]
    })

    print(funds.totalFundsRequired)
    print(funds.marginInfo.totalMargin)
    ```

    Use this pattern to estimate margin for a single HDFCBANK futures order.

=== "Strategy Order"

    ```python
    from nubra_python_sdk.refdata.instruments import InstrumentData
    from nubra_python_sdk.marketdata.market_data import MarketData
    from nubra_python_sdk.start_sdk import InitNubraSdk, NubraEnv
    from nubra_python_sdk.trading.trading_data import NubraTrader
        
    nubra = InitNubraSdk(NubraEnv.PROD, api_key_login=True)
    instruments = InstrumentData(nubra)
    market_data = MarketData(nubra)
    trader = NubraTrader(nubra)

    nifty_options_df = instruments.get_instruments_dataframe(exchange="NSE")
    nifty_options = nifty_options_df[
        (nifty_options_df["asset"] == "NIFTY")
        & (nifty_options_df["derivative_type"] == "OPT")
    ].copy()

    if nifty_options.empty:
        raise ValueError("No active NIFTY option contracts found")

    nearest_expiry = nifty_options["expiry"].sort_values().iloc[0]
    nearest_expiry_options = nifty_options[nifty_options["expiry"] == nearest_expiry].copy()

    ce_strikes = set(nearest_expiry_options[nearest_expiry_options["option_type"] == "CE"]["strike_price"])
    pe_strikes = set(nearest_expiry_options[nearest_expiry_options["option_type"] == "PE"]["strike_price"])
    common_strikes = sorted(ce_strikes & pe_strikes)

    if not common_strikes:
        raise ValueError(f"No matching CE/PE strikes found for NIFTY expiry {nearest_expiry}")

    strategy_strike = int(common_strikes[len(common_strikes) // 2] // 100)

    def get_option_contract(strike, option_type):
        matches = nearest_expiry_options[
            (nearest_expiry_options["strike_price"] == strike * 100)
            & (nearest_expiry_options["option_type"] == option_type)
        ]
        if matches.empty:
            raise ValueError(f"No contract found for NIFTY {strike} {option_type} on expiry {nearest_expiry}")
        contract = matches.iloc[0]
        ref_id = int(contract["ref_id"])
        quote = market_data.quote(ref_id=ref_id, levels=1)
        return ref_id, quote.orderBook.last_traded_price

    call_ref_id, call_ltp = get_option_contract(strategy_strike, "CE")
    put_ref_id, put_ltp = get_option_contract(strategy_strike, "PE")
    strategy_base_qty = 65

    funds = trader.get_margin({
        "requestType": "NEW",
        "orders": [
            {
                "isMultiLeg": True,
                "qty": strategy_base_qty,
                "side": "BUY",
                "deliveryType": "CNC",
                "priceType": "LIMIT",
                "validityType": "DAY",
                "executionMode": "ENTRY",
                "entryPrice": call_ltp + put_ltp,
                "legs": [
                    {"refId": call_ref_id, "unitQty": 1},
                    {"refId": put_ref_id, "unitQty": 1}
                ],
                "stratTags": ["python-sdk-v3-long-straddle-margin"],  # Use one tag only. Use hyphens only; no underscores, spaces, colons, plus signs, timestamps, or other special characters.
            }
        ]
    })

    print(funds.totalFundsRequired)
    print(funds.marginInfo.totalMargin)
    ```

    Use this pattern to estimate funds for one strategy order. The example resolves the nearest active NIFTY expiry and a valid shared CE/PE strike automatically. The top-level `qty` is the common executable base quantity for the strategy, and each leg uses signed `unitQty` as its lot multiplier.

=== "Bear Call Spread"

    ```python
    from nubra_python_sdk.refdata.instruments import InstrumentData
    from nubra_python_sdk.marketdata.market_data import MarketData
    from nubra_python_sdk.start_sdk import InitNubraSdk, NubraEnv
    from nubra_python_sdk.trading.trading_data import NubraTrader
        
    nubra = InitNubraSdk(NubraEnv.PROD, api_key_login=True)
    instruments = InstrumentData(nubra)
    market_data = MarketData(nubra)
    trader = NubraTrader(nubra)

    nifty_options_df = instruments.get_instruments_dataframe(exchange="NSE")
    nifty_options = nifty_options_df[
        (nifty_options_df["asset"] == "NIFTY")
        & (nifty_options_df["derivative_type"] == "OPT")
    ].copy()

    if nifty_options.empty:
        raise ValueError("No active NIFTY option contracts found")

    nearest_expiry = nifty_options["expiry"].sort_values().iloc[0]
    nearest_expiry_options = nifty_options[nifty_options["expiry"] == nearest_expiry].copy()

    ce_strikes = sorted(nearest_expiry_options[nearest_expiry_options["option_type"] == "CE"]["strike_price"].unique())

    if len(ce_strikes) < 2:
        raise ValueError(f"Not enough CE strikes found for NIFTY expiry {nearest_expiry}")

    spread_start = max(0, (len(ce_strikes) // 2) - 1)
    short_strike = int(ce_strikes[spread_start] // 100)
    long_strike = int(ce_strikes[spread_start + 1] // 100)

    def get_option_contract(strike, option_type):
        matches = nearest_expiry_options[
            (nearest_expiry_options["strike_price"] == strike * 100)
            & (nearest_expiry_options["option_type"] == option_type)
        ]
        if matches.empty:
            raise ValueError(f"No contract found for NIFTY {strike} {option_type} on expiry {nearest_expiry}")
        contract = matches.iloc[0]
        ref_id = int(contract["ref_id"])
        quote = market_data.quote(ref_id=ref_id, levels=1)
        return ref_id, quote.orderBook.last_traded_price

    short_call_ref_id, short_call_ltp = get_option_contract(short_strike, "CE")
    long_call_ref_id, long_call_ltp = get_option_contract(long_strike, "CE")
    strategy_base_qty = 65

    funds = trader.get_margin({
        "requestType": "NEW",
        "orders": [
            {
                "isMultiLeg": True,
                "qty": strategy_base_qty,
                "side": "BUY",
                "deliveryType": "CNC",
                "priceType": "LIMIT",
                "validityType": "DAY",
                "executionMode": "ENTRY",
                "entryPrice": -short_call_ltp + long_call_ltp,
                "legs": [
                    {"refId": short_call_ref_id, "unitQty": -1},
                    {"refId": long_call_ref_id, "unitQty": 1}
                ],
                "stratTags": ["python-sdk-v3-bear-call-spread-margin"],  # Use one tag only. Use hyphens only; no underscores, spaces, colons, plus signs, timestamps, or other special characters.
            }
        ]
    })

    print(funds.totalFundsRequired)
    print(funds.marginInfo.totalMargin)
    ```

    Use this pattern to estimate margin for one bear call spread strategy unit. The example automatically picks two adjacent CE strikes from the nearest active NIFTY expiry.

<a id="page-trading-orders-get-margin--request-contract"></a>
## Request Contract

| Field | Type | Required | Meaning |
| --- | --- | ---: | --- |
| `requestType` | `str` | yes | request label sent to Trading API V3 funds-required API. Use `NEW` when estimating funds for a new order before placement. |
| `orders` | `list[IntentOrderStruct]` | yes | order payloads to estimate |
| `orders[].refId` | `int` | conditional | single-leg instrument reference ID |
| `orders[].qty` | `int` | yes | single-order quantity or common executable strategy quantity |
| `orders[].side` | `str` | conditional | `BUY` or `SELL`; required for single-leg orders and recommended for strategy orders |
| `orders[].deliveryType` | `str` | yes | `IDAY` or `CNC` |
| `orders[].priceType` | `str` | no | `LIMIT` or `MARKET` |
| `orders[].validityType` | `str` | no | `DAY`, `IOC`, or `GTE` |
| `orders[].executionMode` | `str` | no | `ENTRY`, `EXIT`, or `ENTRY_AND_EXIT` |
| `orders[].entryPrice` | `int` | conditional | single-order price or strategy net price |
| `orders[].entryConfig` | `dict` | no | entry trigger or timed-entry conditions |
| `orders[].exitConfig` | `dict` | no | stop-loss, target, trailing, or timed exit conditions |
| `orders[].icebergInfo` | `dict` | no | iceberg fields |
| `orders[].isMultiLeg` | `bool` | yes | `False` for single-leg estimates; `True` for strategy order estimates |
| `orders[].legs` | `list[dict]` | conditional | required when `isMultiLeg=True` |
| `orders[].legs[].refId` | `int` | yes for leg | leg instrument reference ID |
| `orders[].legs[].unitQty` | `int` | yes for leg | signed leg lot multiplier |

<a id="page-trading-orders-get-margin--condition-fields"></a>
## Condition Fields

| Field | Meaning |
| --- | --- |
| `entryConfig.entryTime` | timed entry |
| `entryConfig.triggers.ltp.above.value` | trigger when live price moves above the threshold |
| `entryConfig.triggers.ltp.below.value` | trigger when live price moves below the threshold |
| `entryConfig.triggers.ltp.atOrAbove.value` | trigger when live price reaches or exceeds the threshold |
| `entryConfig.triggers.ltp.atOrBelow.value` | trigger when live price reaches or falls below the threshold |
| `exitConfig.stoplossParams.stoplossTriggerPrice.value` | stop-loss trigger |
| `exitConfig.stoplossParams.stoplossLimitPrice.value` | stop-loss limit |
| `exitConfig.stoplossParams.stoplossTrailJump` | trailing-stop jump |
| `exitConfig.targetParams.targetProfitTriggerPrice.value` | target trigger |
| `exitConfig.targetParams.targetProfitLimitPrice.value` | target limit |
| `exitConfig.exitTime` | timed exit |

<a id="page-trading-orders-get-margin--response-contract"></a>
## Response Contract

`get_margin()` returns `FundsRequiredResp`.

| Field | Type | Meaning |
| --- | --- | --- |
| `code` | `int` | funds-required result code |
| `marginInfo` | `IntentMarginResp` | Trading API V3 margin information |
| `brokerageInfo` | `IntentBrokerageResp` | brokerage and charges information |
| `totalFundsRequired` | `int` | final funds required for the request |
| `willDefaultBePlacedAsAmo` | `bool` | whether default placement would become AMO |
| `refIdAmoMap` | `dict[str, bool]` | per-ref-id AMO indicator |
| `openOrders` | `int` | open order count when returned |
| `icebergInfo` | `IntentIcebergParams` | iceberg calculation info when returned |

<a id="page-trading-orders-get-margin--margininfo"></a>
### `marginInfo`

| Field | Type | Meaning |
| --- | --- | --- |
| `totalMargin` | `int` | total margin requirement |
| `message` | `str` | margin message |
| `maxAllowedQty` | `int` | maximum allowed quantity |
| `cncSellAllowedQty` | `int` | CNC sell quantity allowed |
| `cncSellAvailableQty` | `int` | CNC sell quantity available |
| `edisDoneQty` | `int` | EDIS completed quantity |
| `edisRemainingQty` | `int` | EDIS remaining quantity |

<a id="page-trading-orders-get-margin--brokerageinfo"></a>
### `brokerageInfo`

| Field | Type | Meaning |
| --- | --- | --- |
| `chargesFloat` | `dict[str, float]` | individual charge components |
| `totalChargesFloat` | `float` | total charges |

<a id="page-trading-orders-get-margin--important-rules"></a>
## Important Rules

!!! important-rules "Important Rules"
    - Use the documented Trading API V3 payload fields for `get_margin()`.
    - Set `requestType: "NEW"` when estimating a new order before placing it.
    - Use `totalFundsRequired` as the top-level funds requirement and inspect `marginInfo.totalMargin` for the margin component.
    - Keep estimate payloads aligned with the order payloads you plan to submit with `create_order()`.
    - Single-leg estimates require `refId`, `qty`, `side`, `deliveryType`, and `isMultiLeg: False`.
    - `MARKET` payloads can be estimated too. Keep them aligned with placement by using `priceType: "MARKET"`, `validityType: "IOC"`, and no `entryPrice`.
    - Multi-leg estimates require `isMultiLeg: True` and a non-empty `legs` list.
    - For strategy order estimates, top-level `qty` is the common executable base quantity and each leg uses signed `unitQty` as its lot multiplier.
    - Pass only one tag inside `stratTags` and do not use underscores.
    - Use environment-correct `refId` values when estimating margins.
    - Prices are typically passed in exchange-native integer units such as paise for NSE instruments.

<a id="page-trading-orders-get-margin--what-to-read-next"></a>
## What To Read Next

1. [Place Order](#page-trading-orders-place-order)
2. [Place Strategy Order](#page-trading-orders-place-flexi-order)
3. [Get Orders](#page-trading-orders-get-order)
4. [Rate Limits & API Usage](#page-ratelimits)

---

Source: docs/python-sdk-v3/trading/realtime-order-updates.md

<a id="page-trading-realtime-order-updates"></a>
<a id="page-trading-realtime-order-updates--realtime-order-updates"></a>
## Realtime Order Updates

Use `OrderUpdate` to receive realtime order-state and trade-execution callbacks over WebSocket.

For Trading API V3 order workflows, call `socket.connect()`. The SDK parses V3 order-stream messages into `NubraToClientIntentUpdateInfoWrapper`.

- `on_order_update` receives non-fill intent-order events such as accepted, rejected, modified, cancelled, triggered, or trail-updated updates
- `on_trade_update` receives fill events when the V3 wrapper contains `trade_fill`
- `on_portfolio_update` is also available on the client when portfolio refresh events are enabled in the stream

!!! note "LLM guidance"
    Use this page when the application needs event-driven Trading API V3 order or trade state over WebSocket. Generate `OrderUpdate(...).connect()` for Trading API V3 order workflows. Use [Get Orders](#page-trading-orders-get-order) for fetched order snapshots, and use order placement or modification pages when the goal is to send trading requests rather than consume live updates.

<a id="page-trading-realtime-order-updates--basic-usage"></a>
## Basic Usage

```python
from nubra_python_sdk.start_sdk import InitNubraSdk, NubraEnv
from nubra_python_sdk.ticker import orderupdate

nubra = InitNubraSdk(NubraEnv.PROD, api_key_login=True)

def on_order_update(msg):
    order = msg.intent_order_response
    if order:
        print("[OrderUpdate]", order.intent_order_id, order.order_status)
        print(order.execution_mode)
        print(order.entry_price)
        print(order.rejection_msg)

def on_trade_update(msg):
    order = msg.intent_order_response
    fill = order.trade_fill if order else None
    if fill:
        print("[TradeUpdate]", fill.ref_id, fill.trade_qty, fill.trade_price)

def on_portfolio_update(msg):
    # Portfolio updates can be frequent, so this is muted by default.
    # print("[PortfolioUpdate]", msg)
    pass

def on_connect(msg):
    print("[status]", msg)

def on_close(reason):
    print("[closed]", reason)

def on_error(err):
    print("[error]", err)

socket = orderupdate.OrderUpdate(
    client=nubra,
    on_order_update=on_order_update,
    on_trade_update=on_trade_update,
    on_portfolio_update=on_portfolio_update,
    on_connect=on_connect,
    on_close=on_close,
    on_error=on_error,
)

socket.connect()
socket.keep_running()
```

<a id="page-trading-realtime-order-updates--callback-contract"></a>
## Callback Contract

| Callback | V3 payload | Meaning |
| --- | --- | --- |
| `on_connect(msg)` | `str` | connection confirmation message |
| `on_close(reason)` | `str` | close reason |
| `on_error(err)` | `str` | socket or callback error |
| `on_order_update(msg)` | `NubraToClientIntentUpdateInfoWrapper` | non-fill Trading API V3 intent-order update |
| `on_trade_update(msg)` | `NubraToClientIntentUpdateInfoWrapper` | fill update where `msg.trade_fill` is present |
| `on_portfolio_update(msg)` | portfolio update wrapper | streamed portfolio refresh event when emitted |

<a id="page-trading-realtime-order-updates--how-v3-updates-are-classified"></a>
## How V3 Updates Are Classified

For Trading API V3, the SDK receives intent-order updates and queues them as `NubraToClientIntentUpdateInfoWrapper`.

- if `msg.trade_fill` is present, the SDK dispatches the event to `on_trade_update`
- if `msg.trade_fill` is absent, the SDK dispatches the event to `on_order_update`

In practice, use `msg.intent_order_response` as the primary object and read fields such as `intent_order_id`, `order_status`, and `trade_fill` from that nested order snapshot for maximum compatibility across SDK builds.

<a id="page-trading-realtime-order-updates--v3-wrapper-fields"></a>
## V3 Wrapper Fields

| Field | Type | Meaning |
| --- | --- | --- |
| `intent_order_response` | `IntentOrderResponseWrapper` | full Trading API V3 order snapshot embedded in the update |
| `intent_order_response_type` | `IntentOrderResponseTypeEnum` | update type such as accept, reject, fill, entry-triggered, exit-triggered, trail-updated, executed, or unsolicited cancel |
| `intent_order_request_type` | `IntentOrderRequestTypeEnum` | request category such as new, modify, or cancel |
| `intent_order_id` | `int` | convenience property for `intent_order_response.intent_order_id` |
| `order_status` | `NubraIntentOrderStatusEnum` | convenience property for `intent_order_response.order_status` |
| `trade_fill` | `TradeFillWrapper` | convenience property for fill data when present |

<a id="page-trading-realtime-order-updates--v3-intent-order-response-fields"></a>
## V3 Intent Order Response Fields

| Field | Type | Meaning |
| --- | --- | --- |
| `intent_order_response.intent_order_id` | `int` | Trading API V3 order identifier |
| `intent_order_response.order_status` | `NubraIntentOrderStatusEnum` | current order status |
| `intent_order_response.intent_order_type` | `str` | intent order type |
| `intent_order_response.is_multi` | `bool` | whether the update is for a multi-leg strategy |
| `intent_order_response.ref_id` | `int` | single-leg reference ID |
| `intent_order_response.refdata` | `RefDataWrapper` | instrument metadata |
| `intent_order_response.legs` | `list[IntentLegWrapper]` | strategy order leg details |
| `intent_order_response.order_side` | `str` | strategy or order side when returned |
| `intent_order_response.delivery_type` | `str` | delivery type |
| `intent_order_response.price_type` | `str` | price type |
| `intent_order_response.validity_type` | `str` | validity type |
| `intent_order_response.good_till_date` | `int` | good-till date/time when returned |
| `intent_order_response.execution_mode` | `str` | execution mode |
| `intent_order_response.entry_price` | `int` | entry price |
| `intent_order_response.order_price` | `int` | order price |
| `intent_order_response.ltp` | `int` | latest traded price |
| `intent_order_response.order_qty` | `int` | order quantity |
| `intent_order_response.filled_qty` | `int` | filled quantity |
| `intent_order_response.filled_price` | `int` | filled price |
| `intent_order_response.filled_at` | `int` | fill timestamp |
| `intent_order_response.expiry_time` | `int` | expiry timestamp |
| `intent_order_response.entry_config` | `IntentEntryConfigWrapper` | entry trigger or timed-entry state |
| `intent_order_response.exit_triggers` | `list[IntentExitTriggerWrapper]` | stop-loss, target, trailing, or timed-exit trigger state |
| `intent_order_response.entry_open` | `list[IntentLegOpenWrapper]` | open entry leg details when returned |
| `intent_order_response.exit_open` | `list[IntentLegOpenWrapper]` | open exit leg details when returned |
| `intent_order_response.iceberg_info` | `IntentIcebergParamsWrapper` | iceberg slicing fields when returned |
| `intent_order_response.trade_fill` | `TradeFillWrapper` | fill details when present |
| `intent_order_response.nubra_timestamps` | `NubraIntentTimestampsWrapper` | lifecycle timestamps |
| `intent_order_response.position_id` | `str` | linked position ID when available |
| `intent_order_response.strat_tags` | `list[str]` | strategy tags. Tag values use hyphen-separated text only. |
| `intent_order_response.echo_fields` | `str` | echo metadata |
| `intent_order_response.rejection_msg` | `str` | rejection reason when rejected |

<a id="page-trading-realtime-order-updates--v3-nested-fields"></a>
## V3 Nested Fields

<a id="page-trading-realtime-order-updates--trade-fill"></a>
### Trade Fill

| Field | Meaning |
| --- | --- |
| `trade_fill.ref_id` | filled instrument reference ID |
| `trade_fill.trade_qty` | filled trade quantity |
| `trade_fill.trade_price` | filled trade price |

<a id="page-trading-realtime-order-updates--entry-config"></a>
### Entry Config

| Field | Meaning |
| --- | --- |
| `entry_config.entry_time` | timed entry timestamp |
| `entry_config.condition_operator` | condition operator when multiple conditions are present |
| `entry_config.conditions[].kind.ltp_condition_kind` | entry LTP condition kind |
| `entry_config.conditions[].threshold` | entry condition threshold |
| `entry_config.conditions[].status` | entry condition status |

<a id="page-trading-realtime-order-updates--exit-triggers"></a>
### Exit Triggers

| Field | Meaning |
| --- | --- |
| `exit_triggers[].kind` | trigger kind such as stop-loss, target profit, trailing stop, or exit time |
| `exit_triggers[].condition_kind` | condition kind |
| `exit_triggers[].trigger_price` | trigger price |
| `exit_triggers[].limit_price` | limit price |
| `exit_triggers[].trail_jump` | trailing stop jump |
| `exit_triggers[].status` | exit trigger status |
| `exit_triggers[].algo_trigger_price` | algorithm trigger price when returned |
| `exit_triggers[].algo_limit_price` | algorithm limit price when returned |
| `exit_triggers[].exit_time` | timed-exit timestamp |

<a id="page-trading-realtime-order-updates--legs"></a>
### Legs

| Field | Meaning |
| --- | --- |
| `legs[].ref_id` | leg reference ID |
| `legs[].unit_qty` | signed leg quantity; positive values are buy legs and negative values are sell legs |
| `legs[].order_qty` | leg order quantity |
| `legs[].filled_qty` | leg filled quantity |
| `legs[].filled_price` | leg fill price |
| `legs[].refdata` | leg instrument metadata |

<a id="page-trading-realtime-order-updates--lifecycle-timestamps"></a>
### Lifecycle Timestamps

| Field | Meaning |
| --- | --- |
| `nubra_timestamps.intent_created_at` | intent order creation timestamp |
| `nubra_timestamps.sent_to_colo_at` | time sent to execution layer |
| `nubra_timestamps.filled_at` | fill timestamp |
| `nubra_timestamps.cancelled_at` | cancellation timestamp |
| `nubra_timestamps.last_modified_at` | last modification timestamp |

<a id="page-trading-realtime-order-updates--v3-event-types"></a>
## V3 Event Types

| Field | Values |
| --- | --- |
| `intent_order_response_type` | `INTENT_ORDER_RESPONSE_TYPE_ACCEPT`, `INTENT_ORDER_RESPONSE_TYPE_REJECT`, `INTENT_ORDER_RESPONSE_TYPE_FILLED`, `INTENT_ORDER_RESPONSE_TYPE_ENTRY_TRIGGERED`, `INTENT_ORDER_RESPONSE_TYPE_EXIT_SL_TRIGGERED`, `INTENT_ORDER_RESPONSE_TYPE_EXIT_TP_TRIGGERED`, `INTENT_ORDER_RESPONSE_TYPE_TRAIL_UPDATED`, `INTENT_ORDER_RESPONSE_TYPE_EXECUTED`, `INTENT_ORDER_RESPONSE_TYPE_UNSOLICITED_CANCEL` |
| `intent_order_request_type` | `INTENT_ORDER_REQUEST_TYPE_NEW`, `INTENT_ORDER_REQUEST_TYPE_MOD`, `INTENT_ORDER_REQUEST_TYPE_CANCEL` |
| `order_status` | `INTENT_ORDER_STATUS_OPEN`, `INTENT_ORDER_STATUS_EXECUTED`, `INTENT_ORDER_STATUS_CANCELLED`, `INTENT_ORDER_STATUS_REJECTED`, `INTENT_ORDER_STATUS_GTE`, `INTENT_ORDER_STATUS_EXPIRED` |

<a id="page-trading-realtime-order-updates--important-rules"></a>
## Important Rules

!!! important-rules "Important Rules"
    - Call `socket.connect()` for Trading API V3 order workflows.
    - This is a realtime streaming feed, not a snapshot API.
    - Use `msg.intent_order_id` and `msg.order_status` for common V3 routing.
    - Use `msg.trade_fill` to identify V3 fill events.
    - For strategy orders, inspect `intent_order_response.legs[]`; the strategy still has one `intent_order_id`.
    - Price fields such as `entry_price`, `order_price`, `filled_price`, `trade_price`, and `ltp` are typically returned in exchange-native integer units such as paise for NSE instruments.
    - Keep the process alive with `keep_running()` or your own long-lived thread or event-management flow.
    - Use [Get Orders](#page-trading-orders-get-order) when you need a fetched snapshot of current order state instead of a live stream.

<a id="page-trading-realtime-order-updates--what-to-read-next"></a>
## What To Read Next

1. [Get Orders](#page-trading-orders-get-order)
2. [Place Order](#page-trading-orders-place-order)
3. [Modify Order](#page-trading-orders-modify-order)
4. [Cancel Order](#page-trading-orders-cancel-order)

---

Source: docs/python-sdk-v3/trading/exit-all-positions.md

<a id="page-trading-exit-all-positions"></a>
<a id="page-trading-exit-all-positions--exit-all-positions"></a>
## Exit All Positions

Use `trader.exit_all_positions(at_market_price=True)` to exit all open positions from the trading client.

This method checks open positions and places opposite-side exit orders for positions with non-zero `netQuantity`.

!!! warning "State-changing method"
    `exit_all_positions()` places exit orders. Use it only when you want to square off all open positions for the account.

<a id="page-trading-exit-all-positions--basic-usage"></a>
## Basic Usage

```python
from nubra_python_sdk.start_sdk import InitNubraSdk, NubraEnv
from nubra_python_sdk.trading.trading_data import NubraTrader

<a id="page-trading-exit-all-positions--use-nubraenvprod-with-api-key-login-on-nubra-cloud"></a>
# Use NubraEnv.PROD with api_key_login=True on Nubra Cloud.
nubra = InitNubraSdk(NubraEnv.PROD, api_key_login=True)

trader = NubraTrader(nubra)

response = trader.exit_all_positions(at_market_price=True)
print(response)
```

<a id="page-trading-exit-all-positions--behavior"></a>
## Behavior

When `at_market_price=True`, the SDK submits exit orders with:

| Field | Value |
|---|---|
| `side` | Opposite of the open position side |
| `orderQty` | Absolute value of the open `netQuantity` |
| `deliveryType` | Same delivery type as the open position |
| `priceType` | `MARKET` |
| `validityType` | `IOC` |
| `executionMode` | `ENTRY` |

If there are no open positions, the method returns `[]`.

<a id="page-trading-exit-all-positions--response"></a>
## Response

The response contains the order confirmations returned by the V3 order flow.

```python
orders=[
    IntentOrderResponse(
        intentOrderId=14620,
        status="OPEN",
        refId=73361,
        orderQty=2,
        deliveryType="IDAY",
        priceType="MARKET",
        validityType="IOC",
        executionMode="ENTRY",
        side="SELL",
    )
]
```

The immediate response confirms that the exit orders were submitted. Use [Get Order](#page-trading-orders-get-order) or [Realtime Order Updates](#page-trading-realtime-order-updates) to confirm the final fill, cancellation, or rejection state.

<a id="page-trading-exit-all-positions--important-rules"></a>
## Important Rules

- `exit_all_positions()` is called on `NubraTrader`, not `NubraPortfolio`.
- Only positions with non-zero `netQuantity` and `status="OPEN"` are targeted.
- Long positions are exited with `SELL` orders.
- Short positions are exited with `BUY` orders.
- Closed or zero-quantity positions are skipped.

<a id="page-trading-exit-all-positions--what-to-read-next"></a>
## What To Read Next

1. [Get Order](#page-trading-orders-get-order)
2. [Realtime Order Updates](#page-trading-realtime-order-updates)
3. [Positions](#page-trading-portfolio-positions)

---

Source: docs/python-sdk-v3/trading/portfolio/holdings.md

<a id="page-trading-portfolio-holdings"></a>
<a id="page-trading-portfolio-holdings--holdings"></a>
## Holdings

Use `holdings()` to fetch the current holdings snapshot for the linked account, including invested value, current value, PnL, haircut, pledge-related fields, and holding-level metadata.

!!! note "LLM guidance"
    Use this page for demat inventory and collateral-aware holdings state, not for order placement or intraday execution tracking. Holdings are fetched snapshots of what the account currently owns.

<a id="page-trading-portfolio-holdings--basic-usage"></a>
## Basic Usage

```python
from nubra_python_sdk.portfolio.portfolio_data import NubraPortfolio
from nubra_python_sdk.start_sdk import InitNubraSdk, NubraEnv

nubra = InitNubraSdk(NubraEnv.PROD, api_key_login=True)
portfolio = NubraPortfolio(nubra)

result = portfolio.holdings()
```

`holdings()` returns the Trading API V3 holdings snapshot with the response fields documented below.

<a id="page-trading-portfolio-holdings--accessing-data"></a>
## Accessing Data

```python
print(result.portfolio.clientCode)
print(result.portfolio.holdingStats.investedAmount)
print(result.portfolio.holdingStats.totalPnl)
print(result.portfolio.holdingStats.dayPnl)

if result.portfolio.holdings:
    holding = result.portfolio.holdings[0]
    print(holding.symbol)
    print(holding.quantity)
    print(holding.avgPrice)
    print(holding.prevClose)
    print(holding.lastTradedPrice)
    print(holding.currentValue)
    print(holding.netPnl)
    print(holding.marginBenefit)
    print(holding.availableToPledge)
```

<a id="page-trading-portfolio-holdings--request-contract"></a>
## Request Contract

| Input | Meaning |
| --- | --- |
| `NubraPortfolio(nubra).holdings()` | fetch the Trading API V3 holdings snapshot |

<a id="page-trading-portfolio-holdings--response-contract"></a>
## Response Contract

| Field | Type | Meaning |
| --- | --- | --- |
| `message` | `str` | response message |
| `portfolio.clientCode` | `str` | demat-linked client code |
| `portfolio.holdingStats.investedAmount` | `int` | total invested amount |
| `portfolio.holdingStats.currentValue` | `int` | current market value |
| `portfolio.holdingStats.totalPnl` | `int` | total PnL |
| `portfolio.holdingStats.totalPnlChg` | `float` | total PnL percentage change |
| `portfolio.holdingStats.dayPnl` | `int` | day PnL |
| `portfolio.holdingStats.dayPnlChg` | `float` | day PnL percentage change |
| `portfolio.holdings` | `list[Holding]` | holding-level records |

<a id="page-trading-portfolio-holdings--response-meaning"></a>
## Response Meaning

Important holding-level fields include:

| Field | Meaning |
| --- | --- |
| `refId` | instrument reference ID |
| `symbol` | tradable symbol |
| `quantity` | current held quantity |
| `pledgedQty` | quantity already pledged |
| `t1Qty` | unsettled T+1 quantity |
| `avgPrice` | average acquisition price |
| `prevClose` | previous close |
| `lastTradedPrice` | latest traded price |
| `investedValue` | invested amount for the holding |
| `currentValue` | current marked-to-market value |
| `netPnl` | net holding PnL |
| `dayPnl` | day holding PnL |
| `haircut` | haircut used for collateral valuation |
| `marginBenefit` | margin value available from the holding |
| `availableToPledge` | quantity still available to pledge |
| `isPledgeable` | whether the holding is eligible for pledge |

<a id="page-trading-portfolio-holdings--important-rules"></a>
## Important Rules

!!! important-rules "Important Rules"
    - Holdings are account-state snapshots. The response does not auto-update after it is returned.
    - Use `NubraPortfolio(nubra).holdings()` for Trading API V3 holdings.
    - Holding price, value, and PnL fields are typically returned in exchange-native integer units such as paise for NSE instruments.
    - `pledgedQty`, `availableToPledge`, and `isPledgeable` are holding-specific operational fields and may be absent for instruments where they do not apply.
    - Use holdings for demat inventory and collateral context, not for intraday order-state tracking.

<a id="page-trading-portfolio-holdings--what-to-read-next"></a>
## What To Read Next

1. [Positions](#page-trading-portfolio-positions)
2. [Funds](#page-trading-portfolio-funds)
3. [Get Margin](#page-trading-orders-get-margin)

---

Source: docs/python-sdk-v3/trading/portfolio/positions.md

<a id="page-trading-portfolio-positions"></a>
<a id="page-trading-portfolio-positions--positions"></a>
## Positions

Use `positions()` to fetch current positions for the account with explicit buy, sell, and net quantities.

!!! note "LLM guidance"
    Use this page for fetched portfolio-position state, not for placing or modifying orders. Positions are snapshots of account state after trades and can be used for monitoring, reconciliation, and risk views.

<a id="page-trading-portfolio-positions--basic-usage"></a>
## Basic Usage

```python
from nubra_python_sdk.portfolio.portfolio_data import NubraPortfolio
from nubra_python_sdk.start_sdk import InitNubraSdk, NubraEnv

nubra = InitNubraSdk(NubraEnv.PROD, api_key_login=True)
portfolio = NubraPortfolio(nubra)
result = portfolio.positions()

print(result)
```

The SDK returns the Trading API V3 positions snapshot documented below.

<a id="page-trading-portfolio-positions--accessing-data"></a>
## Accessing Data

```python
print(result.portfolio.clientCode)
print(result.portfolio.positionStats.totalPnl)
print(result.portfolio.positionStats.totalPnlChg)

if result.portfolio.positions:
    first_position = result.portfolio.positions[0]
    print(first_position.symbol)
    print(first_position.buyQuantity)
    print(first_position.sellQuantity)
    print(first_position.netQuantity)
    print(first_position.pnl)
```

<a id="page-trading-portfolio-positions--request-contract"></a>
## Request Contract

| Input | Meaning |
| --- | --- |
| `NubraPortfolio(nubra).positions()` | fetch Trading API V3 positions with buy, sell, and net quantity fields |

<a id="page-trading-portfolio-positions--response-contract"></a>
## Response Contract

| Field | Type | Meaning |
| --- | --- | --- |
| `message` | `str` | response message |
| `portfolio.clientCode` | `str` | trading account client code |
| `portfolio.positionStats.totalPnl` | `int` | total PnL |
| `portfolio.positionStats.totalPnlChg` | `float` | total PnL percentage change |
| `portfolio.positions` | `list[PositionStruct]` | flattened position list |

<a id="page-trading-portfolio-positions--response-meaning"></a>
## Response Meaning

Important position-level fields include:

| Field | Meaning |
| --- | --- |
| `refId` | instrument reference ID |
| `symbol` | tradable symbol |
| `exchange` | exchange such as `NSE` or `BSE` |
| `asset` or `assetType` | instrument asset classification |
| `deliveryType` | product or delivery bucket |
| `orderSide` | direction associated with the position |
| `netQuantity` | net position quantity |
| `buyQuantity` | total buy quantity |
| `sellQuantity` | total sell quantity |
| `lastTradedPrice` | latest price field used for live position valuation |
| `avgPrice`, `avgBuyPrice`, `avgSellPrice` | average trade prices |
| `pnl` | current position profit or loss |
| `pnlChg` | percentage change in PnL |

<a id="page-trading-portfolio-positions--important-rules"></a>
## Important Rules

!!! important-rules "Important Rules"
    - Use `NubraPortfolio(nubra).positions()` for Trading API V3 positions.
    - Position price and PnL fields are typically returned in exchange-native integer units such as paise for NSE instruments.
    - Positions are account-state snapshots. The response does not auto-update after it is returned.
    - Use realtime order or market-data streams when you need continuously updating values instead of a fetched portfolio snapshot.

<a id="page-trading-portfolio-positions--what-to-read-next"></a>
## What To Read Next

1. [Holdings](#page-trading-portfolio-holdings)
2. [Funds](#page-trading-portfolio-funds)
3. [Get Orders](#page-trading-orders-get-order)

---

Source: docs/python-sdk-v3/trading/portfolio/funds.md

<a id="page-trading-portfolio-funds"></a>
<a id="page-trading-portfolio-funds--funds"></a>
## Funds

Use `funds()` to fetch the current funds and margin snapshot for the account, including available cash, blocked margin, collateral, MTM values, brokerage, and withdrawal-related fields.

!!! note "LLM guidance"
    Use this page for fetched capital and margin visibility, not for live streaming updates or pre-trade request-specific margin simulation. Use [Get Margin](#page-trading-orders-get-margin) when the goal is to estimate margin for a specific order payload.

<a id="page-trading-portfolio-funds--basic-usage"></a>
## Basic Usage

```python
from nubra_python_sdk.portfolio.portfolio_data import NubraPortfolio
from nubra_python_sdk.start_sdk import InitNubraSdk, NubraEnv

nubra = InitNubraSdk(NubraEnv.PROD, api_key_login=True)
portfolio = NubraPortfolio(nubra)

result = portfolio.funds()
```

`funds()` returns the Trading API V3 funds and margin snapshot with the response fields documented below.

<a id="page-trading-portfolio-funds--accessing-data"></a>
## Accessing Data

```python
pfm = result.portFundsAndMargin

print(pfm.clientCode)
print(pfm.startOfDayFunds)
print(pfm.netTradingAmount)
print(pfm.netWithdrawalAmount)
print(pfm.totalCollateral)
print(pfm.netMarginAvailable)
print(pfm.totalMarginBlocked)
print(pfm.derivativeMarginBlocked)
print(pfm.brokerage)
```

<a id="page-trading-portfolio-funds--request-contract"></a>
## Request Contract

| Input | Meaning |
| --- | --- |
| `NubraPortfolio(nubra).funds()` | fetch the Trading API V3 funds and margin snapshot |

<a id="page-trading-portfolio-funds--response-contract"></a>
## Response Contract

| Field | Type | Meaning |
| --- | --- | --- |
| `message` | `str` | response message |
| `portFundsAndMargin.clientCode` | `str` | trading account client code |
| `portFundsAndMargin.startOfDayFunds` | `int` | opening funds balance |
| `portFundsAndMargin.netTradingAmount` | `int` | net trading amount |
| `portFundsAndMargin.netWithdrawalAmount` | `int` | net withdrawal amount |
| `portFundsAndMargin.totalCollateral` | `int` | total collateral |
| `portFundsAndMargin.netMarginAvailable` | `int` | currently available margin |
| `portFundsAndMargin.totalMarginBlocked` | `int` | total blocked margin |
| `portFundsAndMargin.derivativeMarginBlocked` | `int` | blocked derivative margin |
| `portFundsAndMargin.brokerage` | `int` | brokerage field when present |

<a id="page-trading-portfolio-funds--response-meaning"></a>
## Response Meaning

Important funds-level fields include:

| Field | Meaning |
| --- | --- |
| `payInCredit` | funds credited through pay-in |
| `payOutDebit` | funds debited through payout |
| `netDerivativePremBuy` | option premium paid |
| `netDerivativePremSell` | option premium received |
| `cashBlockedCncTraded` | cash blocked for CNC trades |
| `cashBlockedCncOpen` | cash blocked for open CNC orders |
| `cashBlockedDerivOpen` | cash blocked for open derivative orders |
| `mtmDeriv` | derivative mark-to-market value |
| `mtmEqIdayCnc` | intraday and CNC equity MTM |
| `mtmEqDelivery` | delivery equity MTM |
| `startOfDayCollateral` | opening collateral value |
| `idayCollateralPledge` | intraday collateral from pledged holdings |
| `idayCollateralPledgeSell` | intraday collateral from sell-side pledge benefit |
| `marginUsedDerivTraded` | used margin for derivative trades |
| `marginBlockDerivOpenOrder` | blocked margin for derivative open orders |
| `marginUsedEqIday` | used intraday equity margin |
| `marginBlockedEqIdayOpen` | blocked intraday equity order margin |

<a id="page-trading-portfolio-funds--important-rules"></a>
## Important Rules

!!! important-rules "Important Rules"
    - Funds are account-state snapshots. The response does not auto-update after it is returned.
    - Use `NubraPortfolio(nubra).funds()` for Trading API V3 funds and margin.
    - Cash, collateral, margin, MTM, and brokerage fields are typically returned in exchange-native integer units such as paise for NSE-linked values.
    - Use `funds()` for available-capital visibility, not as a substitute for pre-trade margin estimation.
    - Use [Get Margin](#page-trading-orders-get-margin) before order placement when you need request-specific margin requirements.

<a id="page-trading-portfolio-funds--what-to-read-next"></a>
## What To Read Next

1. [Positions](#page-trading-portfolio-positions)
2. [Holdings](#page-trading-portfolio-holdings)
3. [Get Margin](#page-trading-orders-get-margin)

---

Source: docs/python-sdk-v3/everythingleftout.md

<a id="page-everythingleftout"></a>
<a id="page-everythingleftout--everything-left-out"></a>
## Everything Left Out

These are potential future additions for the `python-sdk-v3` Trading API V3 order docs. They were intentionally not added to the current place-order page.

<a id="page-everythingleftout--single-order-examples"></a>
## Single Order Examples

All previously tracked single-order examples have been added to `place-order.md`.

<a id="page-everythingleftout--clarifying-notes"></a>
## Clarifying Notes

- Mention near examples that a single order dictionary is accepted because the SDK wraps it as `{"orders": [payload]}` before sending the Trading API V3 create-order request.
- Add a stronger price-unit note near examples, because `entryPrice`, trigger values, stop-loss values, and target values depend on the integer price unit returned by the SDK quote.
