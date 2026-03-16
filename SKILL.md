---
name: zapmail-mailboxes
description: Provision pre-warmed mailboxes via ZapMail and add to SmartLead. Use when the user asks to set up new email accounts, create sending infrastructure, add mailboxes, or scale outreach capacity.
argument-hint: [keywords or "status"]
disable-model-invocation: true
---

# ZapMail Mailbox Provisioning

Provision pre-warmed Google Workspace mailboxes via ZapMail API and integrate them into SmartLead with deliverability-optimized settings. Mailboxes come pre-warmed (12+ weeks) — ready to send cold email from day one.

## API References

### ZapMail API
- **Base URL**: `https://api.zapmail.ai/api`
- **Auth**: `x-auth-zapmail` header with API key
- **Key endpoints**:
  - `POST /v2/domains/ai-finder` — AI-suggested domain names
  - `POST /v2/domains/available` — Check availability + pricing
  - `GET /v2/domains/assignable` — List domains in account
  - `POST /v2/mailboxes` — Create mailboxes on a domain
  - `GET /v2/domains/{id}/dns-records` — Check SPF/DKIM/DMARC status

### SmartLead API
- **Base URL**: `https://server.smartlead.ai/api/v1`
- **Auth**: `?api_key={KEY}` query param
- **Key endpoints**:
  - `POST /email-accounts/save` — Add email account
  - `POST /campaigns/{id}/email-accounts` — Assign to campaign
  - `GET /email-accounts` — List all accounts

## Prerequisites

- `ZAPMAIL_API_KEY` in `.env`
- `SMARTLEAD_API_KEY` in `.env` (already exists)

## Inputs

Ask the user for any missing information:

| Input | Required | Default |
|-------|----------|---------|
| Keywords for domain finder | Yes | — |
| Number of mailboxes | No | 18 |
| Mailboxes per domain | No | 3 |
| Sender name | No | "{{YOUR_NAME}}" |
| Campaign ID | No | — |

If arguments were provided: `$ARGUMENTS`
- If argument is "status" → run status command only

## Process

Read the directive at `outreach/workflows/Directives/zapmail_mailboxes.md` for the full SOP.

**Script location**: `outreach/workflows/Executions/zapmail_mailboxes.py`

### Step 1: Validate API Keys
```bash
cd ~/Projects/agency/outreach/workflows
python3 Executions/zapmail_mailboxes.py status
```
This verifies SmartLead API key and shows current accounts. If ZAPMAIL_API_KEY is missing, tell the user to add it to `.env`.

### Step 2: Find Domains
```bash
python3 Executions/zapmail_mailboxes.py find-domains --keywords "ai,automation,outreach" --count 10
```
Present the available domains with pricing to the user. Let them pick which ones to buy.

### Step 3: User Purchases Domains
Tell the user to purchase selected domains in ZapMail dashboard. This step is manual (purchase API not fully documented yet).

### Step 4: Create Mailboxes
```bash
python3 Executions/zapmail_mailboxes.py create-mailboxes \
  --domains "domain1.com,domain2.com" \
  --per-domain 3 \
  --sender-first "{{YOUR_NAME}}" \
  --sender-last "{{YOUR_LAST_NAME}}"
```
Wait ~5 minutes, then verify DNS:
```bash
python3 Executions/zapmail_mailboxes.py check-dns --domains "domain1.com,domain2.com"
```

### Step 5: User Exports Credentials
Tell the user to export mailbox credentials as CSV from ZapMail dashboard:
1. Mailboxes → Select all new → Export → CSV
2. Save to `outreach/workflows/.tmp/zapmail_credentials.csv`

### Step 6: Add to SmartLead
```bash
python3 Executions/zapmail_mailboxes.py add-to-smartlead \
  --csv .tmp/zapmail_credentials.csv \
  --sender-name "{{YOUR_NAME}}" \
  --max-per-day 35 \
  --warmup-per-day 25
```

### Step 7: Assign to Campaign (if provided)
```bash
python3 Executions/zapmail_mailboxes.py assign-campaign --campaign-id {ID}
```

### Step 8: Update Sender List
After adding, append new email addresses to `DEFAULT_SENDER_EMAILS` in the `/smartlead-campaigns` skill so future campaigns auto-include them.

## SmartLead Settings Per Mailbox
- `max_email_per_day`: **35**
- `warmup_enabled`: **true**
- `total_warmup_per_day`: **25**
- `daily_rampup`: **5**
- `reply_rate_percentage`: **30**

## Error Handling

- **Missing ZAPMAIL_API_KEY**: Tell user to get it from ZapMail dashboard → Settings → API Key, then add to `.env`
- **Missing SMARTLEAD_API_KEY**: Already in `.env` — if invalid, tell user to regenerate
- **Domain not found**: Show available domains in account
- **CSV parse error**: Show found columns vs. expected
- **Rate limits**: Script has built-in 300ms delays

## Output

Present the user with:
1. Summary of new mailboxes created
2. SmartLead account IDs for each
3. Confirmation that warmup is active
4. Updated DEFAULT_SENDER_EMAILS list
5. Direct links to SmartLead dashboard
