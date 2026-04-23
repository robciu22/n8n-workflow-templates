# B2B Angebots-Nachverfolgung

> Automated quote follow-up for technical B2B sales — built from 15 years of experience in industrial drive technology.

---

## Use Case

In technical B2B sales, sent quotes frequently go unanswered. Manual follow-up is time-consuming and inconsistent. This workflow automates the entire follow-up loop — from quote submission to deal close.

**Industry background:** Drive technology, frequency converters, industrial automation (Automotive, Logistics, Food, Steel).

---

## Workflow Logic

```
Customer inquiry received
        ↓
Create CRM entry + tag "Angebot versendet"
        ↓
Wait 5 business days
        ↓
No response? → Send follow-up email (friendly reminder)
        ↓
Wait 5 more business days
        ↓
Still no response? → Internal notification to sales rep
        ↓
Deal won / lost → Close loop, update CRM
```

---

## Nodes Used

| Node | Purpose |
|---|---|
| Webhook | Trigger on new quote submission |
| Wait | 5-day business day timer |
| IF | Check if response received |
| Send Email | Automated follow-up |
| Slack / Teams | Internal sales rep notification |
| HTTP Request | CRM update (HubSpot / Pipedrive / custom) |

---

## Configuration

1. **Webhook URL** — point your CRM or quote tool to the n8n webhook
2. **Email credentials** — SMTP or Gmail node
3. **CRM integration** — adapt HTTP Request node to your CRM API
4. **Notification channel** — Slack, Teams, or Email

---

## DSGVO Note

Customer data processed within this workflow stays within your n8n instance. No third-party services are called unless explicitly configured (e.g. CRM API). Self-hosted n8n recommended.

---

## Files

- `workflow.json` — importable n8n workflow *(coming soon)*
- `README.md` — this file
