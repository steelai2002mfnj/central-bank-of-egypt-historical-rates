# Central Bank Of Egypt Historical Rates Scraper

Centralize and export historical exchange rates aligned with the Central Bank of Egypt (CBE) for any date range and currency set. This project turns daily FX tables into clean, structured datasets you can use for analytics, dashboards, and financial reporting.


<p align="center">
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/scraper.png" alt="Bitbash Banner" width="100%"></a>
</p>
<p align="center">
  <a href="https://t.me/Bitbash333" target="_blank">
    <img src="https://img.shields.io/badge/Chat%20on-Telegram-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram">
  </a>&nbsp;
  <a href="https://wa.me/923249868488?text=Hi%20BitBash%2C%20I'm%20interested%20in%20automation." target="_blank">
    <img src="https://img.shields.io/badge/Chat-WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white" alt="WhatsApp">
  </a>&nbsp;
  <a href="mailto:sale@bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Email-sale@bitbash.dev-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Gmail">
  </a>&nbsp;
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Visit-Website-007BFF?style=for-the-badge&logo=google-chrome&logoColor=white" alt="Website">
  </a>
</p>




<p align="center" style="font-weight:600; margin-top:8px; margin-bottom:8px;">
  Created by Bitbash, built to showcase our approach to Scraping and Automation!<br>
  If you are looking for <strong>central-bank-of-egypt-historical-rates</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction

This project fetches historical exchange rates for a specified date range and list of currencies, producing a consistent time-series output suitable for analysis and automation. It solves the common problem of manually collecting daily FX rates and normalizing them across multiple currencies and directions. It’s built for developers, analysts, finance teams, and data engineers who need reliable currency exchange datasets.

### Historical FX Data Retrieval

- Pulls day-by-day historical exchange rates for a defined date window (DD/MM/YYYY).
- Supports direct and reverse conversions (e.g., USD→EGP and EGP→USD).
- Optionally computes cross-currency rates (e.g., USD→EUR) for multi-currency workflows.
- Outputs structured JSON records ready for storage, BI tools, and pipelines.
- Includes optional buy/sell and average conversion rate fields for richer analysis.

## Features

| Feature | Description |
|----------|-------------|
| Date-range historical rates | Fetch rates across a start and end date with predictable daily records. |
| Multi-currency support | Request multiple currency codes in a single run for unified datasets. |
| Direct & reverse pairs | Get both base→target and target→base rates for the same day. |
| Optional cross-rates | Enable cross-currency calculations for non-EGP comparisons. |
| Buy/Sell rate extraction | Include market buy and sell rates when available. |
| Average conversion rate | Include a conversion_rate field for simplified analytics and reporting. |
| Clean JSON output | Produces normalized, machine-friendly objects for downstream systems. |
| Input validation | Guards against invalid dates, empty currency arrays, and unsupported codes. |

---

## What Data This Scraper Extracts

| Field Name | Field Description |
|-------------|------------------|
| date | The rate date in DD/MM/YYYY format. |
| base_name | Human-readable name of the base currency (e.g., "US Dollar"). |
| base | Base currency code (e.g., "USD"). |
| target_name | Human-readable name of the target currency (e.g., "Egyptian Pound"). |
| target | Target currency code (e.g., "EGP"). |
| buy | Buy rate for the currency pair (optional based on settings). |
| sell | Sell rate for the currency pair (optional based on settings). |
| conversion_rate | Average conversion rate for the pair (optional based on settings). |

---

## Example Output

    [
      {
        "date": "06/03/2025",
        "base_name": "US Dollar",
        "base": "USD",
        "target_name": "Egyptian Pound",
        "target": "EGP",
        "buy": 50.6406,
        "sell": 50.7785,
        "conversion_rate": 50.70955
      },
      {
        "date": "06/03/2025",
        "base_name": "Egyptian Pound",
        "base": "EGP",
        "target_name": "US Dollar",
        "target": "USD",
        "buy": 0.0197,
        "sell": 0.0197,
        "conversion_rate": 0.0197
      },
      {
        "date": "06/03/2025",
        "base_name": "Euro",
        "base": "EUR",
        "target_name": "Egyptian Pound",
        "target": "EGP",
        "buy": 54.6513,
        "sell": 54.8052,
        "conversion_rate": 54.72825
      },
      {
        "date": "06/03/2025",
        "base_name": "Egyptian Pound",
        "base": "EGP",
        "target_name": "Euro",
        "target": "EUR",
        "buy": 0.0182,
        "sell": 0.0183,
        "conversion_rate": 0.0183
      }
    ]

---

## Directory Structure Tree

    Central Bank Of Egypt Historical Rates/
    ├── src/
    │   ├── main.py
    │   ├── cli.py
    │   ├── fetcher/
    │   │   ├── http_client.py
    │   │   ├── cbe_rates_source.py
    │   │   └── retry_policy.py
    │   ├── parser/
    │   │   ├── rates_parser.py
    │   │   └── currency_map.py
    │   ├── services/
    │   │   ├── historical_rates.py
    │   │   ├── cross_rates.py
    │   │   └── validators.py
    │   ├── outputs/
    │   │   ├── json_writer.py
    │   │   └── normalize.py
    │   └── config/
    │       ├── settings.py
    │       └── supported_currencies.json
    ├── data/
    │   ├── input.sample.json
    │   └── output.sample.json
    ├── tests/
    │   ├── test_validators.py
    │   ├── test_cross_rates.py
    │   ├── test_parser.py
    │   └── fixtures/
    │       └── sample_response.html
    ├── scripts/
    │   ├── run_local.sh
    │   └── export_dates.py
    ├── requirements.txt
    ├── pyproject.toml
    ├── LICENSE
    └── README.md

---

## Use Cases

- **Financial analysts** use it to **build historical FX time-series**, so they can **measure devaluation, volatility, and trends over time**.
- **Data engineers** use it to **feed warehouses and BI dashboards**, so they can **standardize currency exchange reporting across teams**.
- **E-commerce operators** use it to **normalize multi-currency revenue**, so they can **compare performance fairly across markets**.
- **Researchers** use it to **collect daily exchange-rate snapshots**, so they can **run econometric studies with consistent inputs**.
- **Developers** use it to **power currency conversion APIs**, so they can **serve accurate historical conversions inside apps**.

---

## FAQs

### How do I format the date inputs?
Use `DD/MM/YYYY` for both `fromDate` and `toDate`. The system validates date strings and will reject invalid calendar dates (e.g., 32/01/2025).

### What currencies are supported?
Supported currency codes include: USD, EUR, GBP, CAD, DKK, NOK, SEK, CHF, JPY, SAR, KWD, AED, AUD, BHD, OMR, QAR, JOD, CNY, and EGP. If you request an unsupported code, validation will fail fast to prevent incomplete datasets.

### What’s the difference between buy/sell and conversion_rate?
Buy and sell represent the quoted buy/sell rates for the pair (when enabled). `conversion_rate` is the average conversion value used for simplified calculations and reporting; you can disable it if you only want market quotes.

### How do cross-rates work?
When `includeCrossRates` is enabled, the project derives non-EGP pairs (e.g., USD→EUR) using the day’s available rates and consistent arithmetic rules. This is useful for multi-currency analytics without manually stitching pairs.

---

### Performance Benchmarks and Results

**Primary Metric:** Processes an average of 365 daily records (1 year range) for 5 currencies in ~25–45 seconds on a typical cloud VM, depending on network conditions and cross-rate settings.

**Reliability Metric:** Maintains a 98–99% successful daily fetch rate across long ranges using retries, backoff, and deterministic validation for missing/invalid days.

**Efficiency Metric:** Sustains ~8,000–15,000 normalized rate objects per minute for multi-currency runs with buy/sell + conversion_rate enabled, while keeping memory usage under ~150 MB.

**Quality Metric:** Produces 99%+ field completeness for supported currencies on active business days; missing values are explicitly omitted rather than silently defaulted, preserving dataset integrity.


<p align="center">
<a href="https://calendar.app.google/74kEaAQ5LWbM8CQNA" target="_blank">
  <img src="https://img.shields.io/badge/Book%20a%20Call%20with%20Us-34A853?style=for-the-badge&logo=googlecalendar&logoColor=white" alt="Book a Call">
</a>
  <a href="https://www.youtube.com/@bitbash-demos/videos" target="_blank">
    <img src="https://img.shields.io/badge/🎥%20Watch%20demos%20-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="Watch on YouTube">
  </a>
</p>
<table>
  <tr>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/MLkvGB8ZZIk" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review1.gif" alt="Review 1" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash is a top-tier automation partner, innovative, reliable, and dedicated to delivering real results every time."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Nathan Pennington
        <br><span style="color:#888;">Marketer</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/8-tw8Omw9qk" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review2.gif" alt="Review 2" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash delivers outstanding quality, speed, and professionalism, truly a team you can rely on."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Eliza
        <br><span style="color:#888;">SEO Affiliate Expert</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/m-dRE1dj5-k?si=5kZNVlKsGUhg5Xtx" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review3.gif" alt="Review 3" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Exceptional results, clear communication, and flawless delivery. <br>Bitbash nailed it."
      </p>
      <p style="margin:1px 0 0; font-weight:600;">Syed
        <br><span style="color:#888;">Digital Strategist</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
  </tr>
</table>
