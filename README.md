[Belgium Kbo Scraper](https://apify.com/parseforge/belgium-kbo-scraper?fpr=data)

![ParseForge Banner](https://images.apifyusercontent.com/wTxwbnRh8X878EoDysptDr1AzClsoPHSsuMaYGmWENw/w:1800/cb:1/aHR0cHM6Ly9naXRodWIuY29tL1BhcnNlRm9yZ2UvYXBpZnktYXNzZXRzL2Jsb2IvYWQzNWNjYzEzZGRkMDY4YjlkNmNiYTMzZjMyMzk2MmUzOWFlZDViMi9iYW5uZXIuanBnP3Jhdz10cnVl.webp)

# 🇧🇪 Belgium KBO/CBE Enterprise Scraper

> 🚀 🇧🇪 **Lookup Belgian companies in the official KBO/CBE registry.** Pull **2M+ Belgian enterprises** worth of data with **14 fields per record**. No API key, no manual data entry.

> 🕒 **Last updated:** 2026-05-05 · **📊 14 fields per record** · **🌍 Belgium** · **💵 from $0.008 per item (FREE tier)**

The **Belgium KBO/CBE Enterprise Scraper** Submit a list of Belgian enterprise numbers and the actor fetches each company's full record from the official KBO/CBE Public Search registry: legal status, start date, all registered names (in French, Dutch, German), legal form, registered seat address, phone, email, web, NACE activity codes, and number of establishment units.

| 🎯 Target Audience | 💡 Primary Use Cases |
| --- | --- |
| Sales teams, compliance officers, researchers, journalists, real-estate analysts, healthcare ops | EU sales & lead gen, Compliance & due diligence, Multi-language onboarding, KYC/AML |

---

## 📋 What the Belgium KBO/CBE Enterprise Scraper does

Highlights of every record returned:

- 🏢 **Enterprise identity.** Names in all registered languages, status, legal situation, start date.
- ⚖️ **Legal info.** Entity type, legal form, capital.
- 📍 **Registered address.** Full Belgian seat address.
- 📞 **Contact.** Phone, email, web.
- 🏷️ **Activity.** NACE-BEL activity codes with descriptions.
- 🏬 **Establishments.** Count of separate establishment units.

> 💡 **Why it matters:** verified, structured data delivered in seconds beats hand-curated spreadsheets that go stale within days. Run this Actor on a schedule and your downstream pipeline always has fresh records.

---

## 🎬 Full Demo

*🚧 Coming soon: a 3-minute walkthrough showing how to go from sign-up to a downloaded Belgium KBO/CBE Enterprise Scraper dataset.*

---

## ⚙️ Input

| Input | Type | Default | Behavior |
| --- | --- | --- | --- |
| `enterpriseNumbers` | array of strings | `required` | Belgian enterprise numbers (10 digits, with or without dots). |
| `language` | string | `"en"` | Output labels: `en`, `fr`, `nl`, or `de`. Names always come back in their registered languages. |
| `maxItems` | integer | `10` | Records to return. Free: max 10. Paid: up to 1,000,000. |

**Example input:**

```
{
    "enterpriseNumbers": ["0203201340", "0417497106"],
    "language": "en",
    "maxItems": 100
}
```

---

## 📊 Output

Each record contains **14 fields**. Download the dataset as CSV, Excel, JSON, or XML.

### 🧾 Top fields

- `enterpriseNumber`
- `names`
- `status`
- `legalForm`
- `startDate`
- `address`
- `phone`
- `email`
- `website`
- `establishmentUnitsCount`

---

## ✨ Why choose this Actor

- 🛠️ **No infrastructure** to maintain. The Apify cloud handles scheduling, retries, proxies, and storage.
- 🌍 **Verified source data.** Records come from authoritative public sources, not third-party aggregators.
- 🔁 **Repeatable runs.** Schedule monthly, weekly, or hourly to keep your pipeline always fresh.
- 📊 **Multiple export formats.** CSV, Excel, JSON, XML out of the box.
- 💵 **Pay only for what you use.** Pay-per-result-item pricing, free preview included.

---

## 💼 Business use cases

### 📊 EU sales & lead gen

Enrich CRM records of Belgian customers and prospects with verified company status and language-specific names.

### 💼 Compliance & due diligence

Verify the registered status and legal form of every Belgian counterparty before contracting.

### 🌍 Multi-language onboarding

Pull each company's official French, Dutch, and German names for invoice and contract generation.

### 🔍 KYC/AML

Validate Belgian counterparties against the official enterprise registry as part of a broader KYC pipeline.

---

## 📈 How it compares to alternatives

| Approach | Cost | Coverage | Refresh | Filters | Setup |
| --- | --- | --- | --- | --- | --- |
| **⭐ Belgium KBO/CBE Enterprise Scraper** *(this Actor)* | $5 free credit, then pay-per-use | Full source coverage | **Live per run** | Source-native filters supported | ⚡ 2 min |
| Build your own scraper | Engineering hours | Full once built | Whenever you maintain it | Custom code | 🐢 Days to weeks |
| Paid managed APIs | $$$ monthly | Vendor-defined | Live | Vendor-defined | ⏳ Hours |
| Third-party data dumps | Varies | Subset, often stale | Periodic | None | 🕒 Variable |

Pick this Actor when you want broad coverage, server-side filtering, and no pipeline maintenance.

---

## 🚀 How to use

1. [Create a free account](https://console.apify.com/sign-up?fpr=vmoqkp) on Apify (includes $5 in free credit).
2. Open the **Belgium KBO/CBE Enterprise Scraper** Actor page.
3. Fill out the input form and click **Start**.
4. Download your dataset in CSV, Excel, JSON, or XML.

---

## 🌟 Beyond business use cases

### 🎓 Research and academia

Economists studying the Benelux corporate landscape can build datasets segmented by NACE-BEL activity and entity type.

### 🎨 Personal and creative

Genealogy researchers can map family-business networks through the KBO public registry.

### 🤝 Non-profit and civic

Transparency organizations can monitor the formation, name changes, and dissolution of Belgian companies in their domain.

### 🧪 Experimentation

Data engineers can use the multi-language names as a real-world translation/entity-resolution benchmark.

---

## 🤖 Ask an AI assistant about this scraper

Open a ready-to-send prompt about this ParseForge actor in the AI of your choice:

- 💬 [**ChatGPT**](https://chat.openai.com/?q=How%20do%20I%20use%20the%20%F0%9F%87%A7%F0%9F%87%AA%20Belgium%20KBO/CBE%20Enterprise%20Scraper%20by%20ParseForge%20on%20Apify%3F%20Show%20me%20input%20examples%2C%20output%20fields%2C%20common%20use%20cases%2C%20and%20how%20to%20integrate%20it%20into%20a%20workflow.)
- 🧠 [**Claude**](https://claude.ai/new?q=How%20do%20I%20use%20the%20%F0%9F%87%A7%F0%9F%87%AA%20Belgium%20KBO/CBE%20Enterprise%20Scraper%20by%20ParseForge%20on%20Apify%3F%20Show%20me%20input%20examples%2C%20output%20fields%2C%20common%20use%20cases%2C%20and%20how%20to%20integrate%20it%20into%20a%20workflow.)
- 🔍 [**Perplexity**](https://perplexity.ai/search?q=How%20do%20I%20use%20the%20%F0%9F%87%A7%F0%9F%87%AA%20Belgium%20KBO/CBE%20Enterprise%20Scraper%20by%20ParseForge%20on%20Apify%3F%20Show%20me%20input%20examples%2C%20output%20fields%2C%20common%20use%20cases%2C%20and%20how%20to%20integrate%20it%20into%20a%20workflow.)
- 🅒 [**Copilot**](https://copilot.microsoft.com/?q=How%20do%20I%20use%20the%20%F0%9F%87%A7%F0%9F%87%AA%20Belgium%20KBO/CBE%20Enterprise%20Scraper%20by%20ParseForge%20on%20Apify%3F%20Show%20me%20input%20examples%2C%20output%20fields%2C%20common%20use%20cases%2C%20and%20how%20to%20integrate%20it%20into%20a%20workflow.)

---

## ❓ Frequently Asked Questions

### Where does the data come from?

From `kbopub.economie.fgov.be`, the Belgian Federal Public Service Economy's official KBO/CBE Public Search registry.

### Why are some company names in French, Dutch, and German?

Belgian companies are typically registered with names in two or three official languages. The actor returns each registered name with its language tag.

### What's the difference between KBO and CBE?

Same registry, different language acronyms: KBO is Dutch (Kruispuntbank van Ondernemingen), CBE is French (Carrefour des Entreprises). The actor accepts the `language` parameter to control which acronym appears in field labels.

### Can I search by company name?

No. The KBO public search is direct-by-number only; name search is restricted. Use a separate Belgian directory to find numbers, then feed them in here.

### How do I find a Belgian enterprise number?

Enterprise numbers are 10 digits and appear on every Belgian invoice, BTW/TVA registration, and corporate filing. They're also indexed by every Belgian B2B directory.

---

## 🔌 Integrate with any app

Connect this Actor to your stack via the [Apify integrations](https://docs.apify.com/platform/integrations) catalog:

- 📊 **Make / Zapier / n8n**  -  trigger scrapes from any business workflow.
- 💬 **Slack / Discord**  -  get a notification when a run finishes.
- 📁 **Google Drive / Google Sheets**  -  push the dataset directly into a spreadsheet.
- 📨 **Gmail / Mailchimp / HubSpot**  -  automate outreach with the scraped leads.
- 🔌 **Apify CLI / SDK**  -  programmatic control from Python, Node.js, or any HTTP client.
- ⚡ **Webhooks**  -  POST run results to any endpoint when complete.

---

## 🔗 Recommended Actors

- 🔧 [**FINRA BrokerCheck Scraper**](https://apify.com/parseforge/finra-brokercheck-scraper)
- 🔧 [**UK Companies House Scraper**](https://apify.com/parseforge/uk-companies-house-scraper)
- 🔧 [**SEC EDGAR Full-Text Search**](https://apify.com/parseforge/sec-edgar-full-text-search-scraper)
- 🔧 [**Crunchbase Scraper**](https://apify.com/parseforge/crunchbase-scraper)
- 🔧 [**OpenSecrets Scraper**](https://apify.com/parseforge/opensecrets-scraper)

---

> **Disclaimer:** This Actor scrapes only publicly accessible data. We do not collect personal information beyond what is voluntarily published by the source. Do not use the data for unauthorized contact, spam, or any purpose violating applicable laws or the source site's Terms of Service. Respect [GDPR](https://gdpr.eu/), [CCPA](https://oag.ca.gov/privacy/ccpa), and applicable consumer-protection laws. ParseForge is not affiliated with any source site.

---

**🆘 Need Help?** [**Open our contact form**](https://tally.so/r/BzdKgA) to request a new scraper, propose a custom data project, or report an issue.