<p align="center">
  <img src="docs/social-preview.png" alt="Client Finder Agent" width="720">
</p>

<h1 align="center">Client Finder Agent</h1>

<p align="center">
  <b>Find local businesses, verify their contact details, and send only the outreach you approve.</b><br>
  Open-source, consent-first lead research for freelancers and small agencies.
</p>

<p align="center">
  <a href="https://github.com/akshcoder2/client-finder-agent/actions/workflows/tests.yml"><img alt="tests" src="https://github.com/akshcoder2/client-finder-agent/actions/workflows/tests.yml/badge.svg"></a>
  <a href="LICENSE"><img alt="MIT licence" src="https://img.shields.io/badge/licence-MIT-blue.svg"></a>
  <img alt="Python 3.10+" src="https://img.shields.io/badge/python-3.10%2B-blue.svg">
  <a href="CONTRIBUTING.md"><img alt="PRs welcome" src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg"></a>
</p>

---

## Who is this for?

- **Freelance web designers, developers, and marketers** who sell to local shops, clinics, and studios (dentists, salons, interior designers, bakeries, and so on).
- **Small agencies** that want a repeatable, reviewable prospecting process instead of a spreadsheet and copy-paste.
- **Anyone who wants lead research without scraping logged-in sites or sending mail blindly.**

It is built for India-based sellers first (Indore and Madhya Pradesh defaults, `Asia/Kolkata` timezone), but it works for any city.

## Why it is different

| Typical "lead gen" bot | Client Finder Agent |
| --- | --- |
| Scrapes logged-in LinkedIn search results | Uses the **official Google Places API** and **your own LinkedIn CSV export** |
| Sends mail automatically | **Nothing is sent** unless you approve the draft and run `send --live` |
| Guesses email addresses | Guessed addresses are labelled `guessed` and **can never be auto-approved** |
| No opt-out | Every email has an opt-out line and `List-Unsubscribe`; replies like "no thanks" go to a permanent suppression list |
| Blasts thousands per day | Hard daily cap, business-hours send window, spacing between sends |

## See it in 60 seconds

No API keys, no network, nothing sent:

```bash
git clone https://github.com/akshcoder2/client-finder-agent.git
cd client-finder-agent
python3 -m pip install -r requirements.txt
python3 agent.py demo
```

Output:

```text
Seeded 6 sample leads · 5 drafts · 1 skipped
CSV: output/leads.csv
Preview: output/outreach-preview.html
This is demo data. Nothing was sent.
```

Open `output/outreach-preview.html` to read the drafted emails, and `output/leads.csv` for the lead sheet. The demo uses invented businesses.

A draft from the demo looks like this (the sender is the sample profile from `config.example.yaml`):

```text
Subject: Smile Dental Clinic + Northstar Studio

Hi Dr. Sharma,

I came across Smile Dental Clinic. I saw your 4.6★ rating on Google Maps and
thought I'd reach out. I'm Aarav from Northstar Studio, and we build simple
websites that bring local businesses more calls.

Would you be open to a quick 10-minute call this week? I can share a couple of
specific ideas — no pitch deck, no pressure.

Best,
Aarav
Northstar Studio
```

---

## The workflow

```
find / import  →  enrich  →  draft  →  review  →  approve  →  send --live  →  check-replies
 (Places, CSV)   (emails)   (templates)  (you)     (you)        (Gmail)       (opt-outs)
```

1. **Find** businesses with `find` (Google Places API) or `import` a LinkedIn / Sales Navigator CSV you exported yourself.
2. **Enrich** by checking each lead's website for a real contact email and scoring it.
3. **Draft** a short, personal email from free templates (or an optional LLM).
4. **Review** the drafts and **approve** the ones you want.
5. **Send** through your Gmail, within your daily cap and send window.
6. **Check replies** so anyone who says no is never contacted again.

---

## Real setup (one time)

### 1. Google Cloud

In the [Google Cloud Console](https://console.cloud.google.com/):

- **Enable APIs:** *Places API (New)*, *Gmail API*, *Google Drive API*.
- **Places key:** Credentials → Create API key → restrict it to Places API (New) → put it in `.env` as `GOOGLE_MAPS_API_KEY`.
- **OAuth client:** Credentials → Create OAuth client ID → *Desktop app* → download the JSON and save it in this folder as **`credentials.json`**.
- If the app is in *Testing* mode, add your own Google account as a **test user**.
- The first real send or upload opens a browser to sign in. The resulting `token.json` is stored locally with `0600` permissions.

### 2. Set up config

```bash
python3 agent.py init     # creates config.yaml and .env from the examples
```

Edit `config.yaml` with your name, company, offer, signature, physical address, targets (niche + city), daily cap, and send window. Set `llm.enabled: true` only if you want LLM-written emails and have set `LLM_API_KEY`.

### 3. LinkedIn (manual export only)

LinkedIn's terms do not allow automated scraping of logged-in search results, so this tool does not do it. Instead:

1. Search in LinkedIn or Sales Navigator, then **export the results to CSV** from the UI.
2. Save it as `input/linkedin.csv`. This folder is gitignored because the file contains personal data.
3. Run `python3 agent.py import --file input/linkedin.csv`.

Common column names are auto-detected (`First Name`, `Last Name`, `Company`, `Email Address`, `Profile URL`, `Title`, `Location`). If an email column is present, it is used at `high` confidence.

---

## Commands

| Command | What it does |
| --- | --- |
| `python3 agent.py demo` | Offline sample run. No keys, no network, no sending. |
| `python3 agent.py find --query "dentist" --location "Indore, India" --limit 20` | Find businesses via Google Places. |
| `python3 agent.py import --file input/linkedin.csv` | Import your LinkedIn / Sales Navigator export. |
| `python3 agent.py run` | Full pipeline: find/import → enrich → draft → export. **Never sends.** |
| `python3 agent.py enrich` | Discover contact emails on prospect websites and score leads. |
| `python3 agent.py draft` | Write drafts for leads with a sendable email. |
| `python3 agent.py review` | Print all drafts to read them. |
| `python3 agent.py approve --high-confidence` | Approve only website-verified emails. |
| `python3 agent.py approve --id 3` | Approve one draft by ID. |
| `python3 agent.py send` | Dry run: shows the queue and the remaining daily cap. |
| `python3 agent.py send --live` | Actually send approved emails through Gmail. |
| `python3 agent.py queue` | Export approved drafts to `output/send-queue.csv`. |
| `python3 agent.py check-replies` | Scan replies for opt-outs and suppress those addresses. |
| `python3 agent.py suppress --email someone@example.com` | Add someone to the do-not-contact list. |
| `python3 agent.py report --drive --sheet` | Export CSV and HTML, then upload the CSV to Drive as a Google Sheet. |
| `python3 agent.py stats` | Show counts: leads, drafts, sends today, suppressed. |

Useful flags: `send --limit 10`, `send --live --ignore-window`.

---

## Scheduling (optional)

Discovery in the morning, sending only during business hours:

```cron
0 7 * * *    cd /path/to/client-finder-agent && python3 agent.py run >> logs/run.log 2>&1
0 10 * * 1-5 cd /path/to/client-finder-agent && python3 agent.py approve --high-confidence >> logs/send.log 2>&1
15 10 * * 1-5 cd /path/to/client-finder-agent && python3 agent.py send --live >> logs/send.log 2>&1
30 18 * * *  cd /path/to/client-finder-agent && python3 agent.py check-replies >> logs/replies.log 2>&1
```

Keep `min_delay_seconds` at 90–180. The daily cap is enforced from the local SQLite history, so retries cannot exceed it.

---

## Safety and compliance

- **Manual review is the default.** Only `send --live` sends, and only approved drafts.
- Emails scraped from websites are `high` or `medium` confidence. Pattern-guessed addresses are `guessed` and can never be auto-approved.
- Every email includes a plain-English opt-out line and a `List-Unsubscribe` header.
- CAN-SPAM requires a valid physical address and honest subject lines. GDPR applies to contacts in the EU and UK. Adjust the footer and targeting to your jurisdiction.
- Respect platform terms: this tool uses Google's official Places API and **manual** LinkedIn CSV exports. It does not scrape logged-in pages, create fake accounts, or send bulk connection requests.
- Consumer Gmail allows roughly 500 sends a day, and Workspace about 2,000. For cold outreach, stay well below that, warm up the mailbox, and prefer a dedicated sending address. Deliverability is not guaranteed.
- Send one short, relevant email. No fake personalisation and no misleading claims.

---

## Project layout

```
agent.py                 CLI entry point
config.yaml              your settings (created by init, gitignored)
.env                     API keys and OAuth paths (created by init, gitignored)
input/linkedin.csv       your manual LinkedIn export (gitignored)
cfagent/
  config.py              config loading
  db.py                  SQLite: leads, emails, sends, suppression
  sources.py             Places API search + LinkedIn CSV import
  enrich.py              website email discovery + lead scoring
  drafting.py            templates + optional LLM drafts
  google_client.py       Gmail send, reply scan, Drive upload
  reports.py             CSV + HTML preview
  cli.py                 all commands
tests/                   offline unit tests
output/                  generated reports (gitignored)
```

Run the tests with `python3 -m pytest -q`. They use fake data and never touch the network.

---

## Contributing

Contributions are welcome, especially:

- More import formats (Apollo, Sales Navigator variants, Google Sheets).
- Better email verification that stays within each site's terms.
- Templates and LLM prompts for specific niches.
- Documentation and translations (Hindi and other Indian languages welcome).

Start with [CONTRIBUTING.md](CONTRIBUTING.md). Ground rules: no login-based scraping, no silent auto-send, and no secrets in commits. If you find a security issue, please report it privately as described in [SECURITY.md](SECURITY.md).

If this saves you time, a star helps other freelancers find it. ⭐

## Licence

[MIT](LICENSE). This project is a tool, not a permission slip. You are responsible for following the law and the terms of the platforms you use in your jurisdiction.
