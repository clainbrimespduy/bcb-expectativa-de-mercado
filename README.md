# BCB Expectativa de Mercado Scraper
> A focused data scraping project that collects and structures market expectation indicators published by Brazil’s Central Bank. It helps analysts and developers turn scattered economic outlook data into clean, usable datasets for analysis and automation.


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
  If you are looking for <strong>bcb-expectativa-de-mercado</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction
This project extracts market expectation data related to Brazilian economic indicators and organizes it into a structured format.
It solves the problem of manually collecting and standardizing expectation metrics that are often spread across multiple pages or releases.
It’s designed for data analysts, economists, developers, and researchers who need reliable expectation data for modeling or reporting.

### Market Expectations Overview
- Targets structured economic expectation indicators released periodically
- Normalizes values for easy comparison over time
- Designed to integrate smoothly into data pipelines
- Suitable for both exploratory analysis and automated workflows

## Features
| Feature | Description |
|----------|-------------|
| Automated data collection | Consistently gathers expectation data without manual effort. |
| Structured outputs | Delivers clean, predictable fields ready for analysis. |
| Scalable architecture | Handles growing datasets and repeated runs efficiently. |
| Configurable inputs | Allows adjustment of sources or parameters with minimal changes. |

---
## What Data This Scraper Extracts
| Field Name | Field Description |
|-------------|------------------|
| indicator | Name of the economic indicator (e.g., inflation, GDP). |
| reference_date | Date or period the expectation refers to. |
| expected_value | Market’s expected value for the indicator. |
| unit | Measurement unit used for the indicator. |
| source | Origin or publication reference of the data. |

---
## Example Output

    [
      {
        "indicator": "Inflation Rate",
        "reference_date": "2025-12",
        "expected_value": 3.75,
        "unit": "percentage",
        "source": "Market Survey"
      }
    ]

---
## Directory Structure Tree

    BCB - Expectativa de Mercado/
    ├── src/
    │   ├── runner.py
    │   ├── spiders/
    │   │   └── expectativa_spider.py
    │   ├── pipelines/
    │   │   └── data_pipeline.py
    │   └── config/
    │       └── settings.json
    ├── data/
    │   ├── samples/
    │   │   └── sample_output.json
    │   └── inputs.json
    ├── requirements.txt
    └── README.md

---
## Use Cases
- **Economists** use it to track expectation trends, so they can forecast economic scenarios more accurately.
- **Data analysts** use it to feed dashboards, so they can visualize market sentiment over time.
- **Developers** use it to automate data ingestion, so they can reduce manual data collection work.
- **Researchers** use it to build datasets, so they can support empirical economic studies.

---
## FAQs
**How do I configure which indicators are collected?**
You can adjust the input configuration file to specify which indicators or periods should be included before running the scraper.

**Is this scraper suitable for long-term historical data?**
Yes, it’s designed to handle repeated runs and can be extended to backfill historical expectation data where available.

**Can the output be integrated into other systems?**
The structured JSON output makes it easy to plug into databases, analytics tools, or downstream APIs.

---
### Performance Benchmarks and Results

**Primary Metric:** Processes dozens of expectation records per run with consistent field accuracy.

**Reliability Metric:** Maintains a high success rate across repeated executions with minimal data loss.

**Efficiency Metric:** Low memory footprint and fast execution suitable for scheduled jobs.

**Quality Metric:** Delivers complete, normalized records ready for direct analytical use.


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
