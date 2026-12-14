# Local Lead Finder — AI-Powered Lead Generation Automation

An end-to-end automation that finds local businesses with weak online presence (no website, low or missing ratings) and generates a personalized cold outreach message for each one — ready to send. Built entirely in **n8n**, using **Apify** for data collection and **OpenAI** for lead qualification and copywriting.

Designed for freelancers and agencies who sell web design, SEO, or digital marketing services and need a steady pipeline of warm, pre-qualified leads — without hours of manual Google Maps research.

---

## 🎯 Problem It Solves

Small local businesses — clinics, salons, real estate agencies, gyms — are often the easiest sales prospects precisely because they're the easiest to overlook: no website, a weak Google listing, few or no reviews. Finding them manually means scrolling through Google Maps city by city, checking each listing one at a time, then writing a custom outreach message for every promising lead. It doesn't scale.

This automation turns that multi-hour task into a form submission and a few minutes of wait time.

---

## 🎥 Demo

> Add a short screen-recording link here (Loom / YouTube): submit the form → watch leads and messages appear in the Google Sheet.

## 🖼️ Screenshots

> Add: (1) the n8n workflow canvas, (2) the intake form, (3) the final Google Sheet with leads and generated messages.

---

## 🧠 How It Works

```
Form submission (City + Business Niche)
        ↓
Apify Google Maps Scraper — pulls matching businesses
        ↓
Code node — filters for weak leads (no website / low or missing rating)
          — cleans the data down to the fields that matter
        ↓
Basic LLM Chain (OpenAI) — writes a personalized outreach message per lead
        ↓
Google Sheets — every qualified lead + its message is logged, ready to send
```

The qualification logic treats a business as a strong prospect when it has **no website**, **no reviews yet**, or **a rating below 4.0** — the clearest public signals that a business is losing customers to competitors who show up better online.

---

## 🛠️ Tech Stack

| Component | Tool Used | Why |
|---|---|---|
| Intake | n8n Form Trigger | Lets anyone run a search by just entering a city and niche — no technical knowledge needed |
| Data collection | [Apify](https://apify.com) Google Maps Scraper | Reliable, structured business data (name, address, rating, website, phone) at scale |
| Lead qualification & cleanup | n8n Code node (JavaScript) | Fast, free, deterministic filtering — no AI cost spent on simple rule checks |
| Outreach copywriting | OpenAI (via Basic LLM Chain) | Generates a natural, specific message per lead instead of a generic template |
| Output | Google Sheets | Familiar, shareable, and easy to hand off to a sales process |

---

## 📁 Repository Structure

```
├── workflows/
│   └── local-lead-finder.json      # The complete n8n workflow
├── screenshots/
└── README.md
```

---

## 🚀 How to Run This Yourself

1. Create a free [n8n](https://n8n.io) account (cloud or self-hosted).
2. Create a free [Apify](https://apify.com) account, get your API token (Settings → API & Integrations), and find a Google Maps scraper actor in the Apify Store.
3. Get an [OpenAI](https://platform.openai.com) API key (billing required; cost per run is minimal).
4. Create a free Google account and connect it via OAuth in n8n for Google Sheets.
5. Import `workflows/local-lead-finder.json`, add your Apify, OpenAI, and Google Sheets credentials, and activate the workflow.
6. Open the form, enter a city and a business niche, and submit.

---

## 📊 Example Output

| Name | Rating | Website | Message |
|---|---|---|---|
| Khareedo Baicho | 5 | No website | "Hi there! I love the name 'Khareedo Baicho,' and it's fantastic to see you have a 5-star rating! I noticed you don't have a website yet..." |
| Nine Keys | 4.5 | No website | "Hi there! I love the name 'Nine Keys' — it has a nice ring to it! I noticed you don't have a website yet..." |

---

## 💡 What I Learned

- Designing a multi-stage lead-generation pipeline: collection → qualification → personalization → delivery
- Combining deterministic logic (Code node) with generative AI only where it adds real value (copywriting), rather than using AI for everything
- Prompt engineering for consistent, on-brand outreach copy at scale
- Making a technical workflow usable by a non-technical person through a simple form front-end

---

## 📬 Contact

> Add your name, LinkedIn, and email here.
