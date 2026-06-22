[Privacy Cookie Compliance Scanner](https://apify.com/taroyamada/privacy-cookie-compliance-scanner?fpr=data)

# Privacy & Cookie Compliance Scanner API | GDPR / CCPA

Extract critical compliance data from arbitrary websites to instantly identify missing cookie banners, outdated privacy policies, and missing consent frameworks. This scraper is a powerful asset for legal consultants, marketing agencies, and privacy professionals looking to generate highly qualified B2B leads by finding businesses that violate GDPR or CCPA regulations. By scanning a custom list of target URLs, the tool evaluates web pages in a real browser environment to detect the presence of proper consent frameworks and extracts structured details about their compliance posture. You can schedule this scanner to run automatically on a weekly basis, building a constant, automated pipeline of high-intent prospects who urgently need remediation services. When a site fails the compliance check, the scraper extracts a clean summary row that includes the specific banner detection failure, the privacy policy freshness date, the exact consent framework identified, and a severity-scored list of recommended actions. This granular scraped data provides the exact details you need to craft highly personalized cold emails or outreach campaigns. Instead of guessing who needs your help, you can scrape thousands of websites using a standard web browser to capture raw HTTP headers and public UI signals without intrusive probing. Whether you are running one-off website audits for local clients or mass-scanning global domains to build a massive contact list, this compliance extraction tool delivers actionable, accurate results.

## Store Quickstart

Run this actor with your target input. Results appear in the Apify Dataset and can be piped to webhooks for real-time delivery. Use `dryRun` to validate before committing to a schedule.

## Key Features

- 🛡️ **Compliance-first** — Produces audit-ready reports mapping findings to standards (WCAG, GDPR, SOC2)
- 🔒 **Non-invasive scanning** — Uses only observable public signals — no intrusive probing
- 📊 **Severity-scored output** — Each finding rated for criticality with remediation guidance
- 📡 **Delta-alerting** — Flag new findings since last run via webhook delivery
- 📋 **Evidence export** — Raw headers/responses captured for compliance documentation

## Use Cases

| Who | Why |
| --- | --- |
| Developers | Automate recurring data fetches without building custom scrapers |
| Data teams | Pipe structured output into analytics warehouses |
| Ops teams | Monitor changes via webhook alerts |
| Product managers | Track competitor/market signals without engineering time |

## Input

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| sites | array | prefilled | List of sites to scan. Each entry requires a homepageUrl; privacyPolicyUrl and cookiePolicyUrl are auto-discovered if om |
| delivery | string | `"dataset"` | Starter path: dataset keeps the first run low-friction. Advanced path: webhook sends the same payload to your endpoint f |
| webhookUrl | string | — | Advanced delivery only: required when delivery is webhook. Must be a valid http(s) URL. |
| snapshotKey | string | `"privacy-cookie-compliance-snapshots"` | Keep this stable when moving from the quickstart to recurring compliance monitoring so policy drift stays comparable run |
| concurrency | integer | `2` | Parallel site checks. Keep at 1-2 for quickstart runs; increase for larger compliance portfolios. |
| batchDelayMs | integer | `500` | Pause between batches to keep scans polite and avoid rate limiting. |
| requestTimeoutSecs | integer | `20` | Per-request timeout for fetching homepage, privacy policy, and cookie policy pages. |
| followRedirects | boolean | `true` | Follow HTTP redirects before scanning pages so canonical URLs are evaluated correctly. |

### Input Example

```
{
  "sites": [
    {
      "homepageUrl": "https://vercel.com",
      "privacyPolicyUrl": "https://vercel.com/legal/privacy-policy",
      "cookiePolicyUrl": "",
      "region": "EU",
      "consentMode": ""
    }
  ],
  "delivery": "dataset",
  "snapshotKey": "privacy-cookie-compliance-snapshots",
  "concurrency": 2,
  "batchDelayMs": 500,
  "requestTimeoutSecs": 20,
  "followRedirects": true,
  "dryRun": false
}
```

## Output

| Field | Type | Description |
| --- | --- | --- |
| `meta` | object |  |
| `alerts` | array |  |
| `results` | array |  |
| `alerts[].siteUrl` | string (url) |  |
| `alerts[].severity` | string |  |
| `alerts[].type` | string |  |
| `alerts[].message` | string |  |

### Output Example

```
{
  "meta": {
    "generatedAt": "2026-06-01T12:00:00.000Z",
    "totals": {
      "total": 2,
      "initial": 0,
      "ok": 1,
      "changed": 1,
      "error": 0,
      "compliant": 1,
      "partial": 1,
      "non_compliant": 1,
      "unknown": 0
    },
    "severityCounts": {
      "critical": 0,
      "high": 1,
      "watch": 1,
      "info": 0
    },
    "alertCount": 3,
    "executiveSummary": {
      "overallStatus": "attention_needed",
      "brief": "2 of 2 site(s) need compliance attention. Top issue: Cookie banner presence changed since last run.",
      "totals": {
        "total": 2,
        "initial": 0,
        "ok": 1,
        "changed": 1,
        "error": 0,
        "compliant": 1,
        "partial": 1,
        "non_compliant": 1,
        "unknown": 0
      },
      "severityCounts": {
        "critical": 0,
        "high": 1,
        "watch": 1,
        "info": 0
```

## API Usage

Run this actor programmatically using the Apify API. Replace `YOUR_API_TOKEN` with your token from [Apify Console → Settings → Integrations](https://console.apify.com/account/integrations).

### cURL

```
curl -X POST "https://api.apify.com/v2/acts/taroyamada~privacy-cookie-compliance-scanner/run-sync-get-dataset-items?token=YOUR_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{ "sites": [ { "homepageUrl": "https://vercel.com", "privacyPolicyUrl": "https://vercel.com/legal/privacy-policy", "cookiePolicyUrl": "", "region": "EU", "consentMode": "" } ], "delivery": "dataset", "snapshotKey": "privacy-cookie-compliance-snapshots", "concurrency": 2, "batchDelayMs": 500, "requestTimeoutSecs": 20, "followRedirects": true, "dryRun": false }'
```

### Python

```
from apify_client import ApifyClient

client = ApifyClient("YOUR_API_TOKEN")
run = client.actor("taroyamada/privacy-cookie-compliance-scanner").call(run_input={
  "sites": [
    {
      "homepageUrl": "https://vercel.com",
      "privacyPolicyUrl": "https://vercel.com/legal/privacy-policy",
      "cookiePolicyUrl": "",
      "region": "EU",
      "consentMode": ""
    }
  ],
  "delivery": "dataset",
  "snapshotKey": "privacy-cookie-compliance-snapshots",
  "concurrency": 2,
  "batchDelayMs": 500,
  "requestTimeoutSecs": 20,
  "followRedirects": true,
  "dryRun": false
})

for item in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(item)
```

### JavaScript / Node.js

```
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: 'YOUR_API_TOKEN' });
const run = await client.actor('taroyamada/privacy-cookie-compliance-scanner').call({
  "sites": [
    {
      "homepageUrl": "https://vercel.com",
      "privacyPolicyUrl": "https://vercel.com/legal/privacy-policy",
      "cookiePolicyUrl": "",
      "region": "EU",
      "consentMode": ""
    }
  ],
  "delivery": "dataset",
  "snapshotKey": "privacy-cookie-compliance-snapshots",
  "concurrency": 2,
  "batchDelayMs": 500,
  "requestTimeoutSecs": 20,
  "followRedirects": true,
  "dryRun": false
});

const { items } = await client.dataset(run.defaultDatasetId).listItems();
console.log(items);
```

## Tips & Limitations

- Schedule weekly runs against your production domains to catch config drift.
- Use webhook delivery to pipe findings into your SIEM (Splunk, Datadog, Elastic).
- For CI integration, block releases on `critical` severity findings using exit codes.
- Combine with `ssl-certificate-monitor` for layered cert + headers coverage.
- Findings include links to official remediation docs — share with dev teams via the webhook payload.

## FAQ

**Is running this against a third-party site legal?**

Passive public-header scanning is generally permitted, but follow your own compliance policies. Only scan sites you have authorization for.

**How often should I scan?**

Weekly for production domains; daily if you have high config-change velocity.

**Can I export to a compliance tool?**

Use webhook delivery or Dataset API — formats map well to Drata, Vanta, OneTrust import templates.

**Is this a penetration test?**

No — this actor performs passive compliance scanning only. No exploitation, fuzzing, or auth bypass.

**Does this qualify as a SOC2 control?**

This actor produces evidence artifacts suitable for SOC2 CC7.1 (continuous monitoring). It is not itself a SOC2 certification.

## Related Actors

Security & Compliance cluster — explore related Apify tools:

- [Security Headers Checker API | OWASP Audit](https://apify.com/taroyamada/security-headers-checker) — Bulk-audit websites for OWASP security headers, grade each response, and monitor header changes between runs.
- [SSL Certificate Monitor API | Expiry + Issuer Changes](https://apify.com/taroyamada/ssl-certificate-monitor) — Check SSL/TLS certificates in bulk, detect expiry and issuer changes, and emit alert-ready rows for ops and SEO teams.
- [DNS / SPF / DKIM / DMARC Audit API](https://apify.com/taroyamada/dns-dmarc-security-checker) — Bulk-audit domains for SPF, DKIM, DMARC, MX, and email-auth posture with grades and fix-ready recommendations.
- [robots.txt AI Policy Monitor | GPTBot ClaudeBot](https://apify.com/taroyamada/robotstxt-ai-checker) — Detect GPTBot, ClaudeBot, Google-Extended, and other AI crawler policies in robots.
- [Data Breach Disclosure Monitor | HIPAA Breach Watch](https://apify.com/taroyamada/data-breach-disclosure-monitor) — Monitor the HHS OCR Breach Portal for new HIPAA data breach disclosures.
- [WCAG Accessibility Checker API | ADA & EAA Compliance Audit](https://apify.com/taroyamada/wcag-accessibility-checker) — Audit websites for WCAG 2.
- [📜 Open-Source License & Dependency Audit API](https://apify.com/taroyamada/open-source-license-dependency-audit) — Audit npm packages for license risk, dependency depth, maintainer activity, and compliance posture.
- [Trust Center & Subprocessor Monitor API](https://apify.com/taroyamada/trust-center-subprocessor-monitor) — Monitor vendor trust centers, subprocessor lists, DPA updates, and security posture changes.

## Cost

**Pay Per Event**:

- `actor-start`: $0.01 (flat fee per run)
- `dataset-item`: $0.003 per output item

**Example**: 1,000 items = $0.01 + (1,000 × $0.003) = **$3.01**

No subscription required — you only pay for what you use.

 

## ⭐ Was this helpful?

If this actor saved you time, please [**leave a ★ rating**](https://apify.com/taroyamada/privacy-cookie-compliance-scanner/reviews) on Apify Store. It takes 10 seconds, helps other developers discover it, and keeps updates free.

Bug report or feature request? Open an issue on the [Issues tab](https://apify.com/taroyamada/privacy-cookie-compliance-scanner/issues) of this actor.