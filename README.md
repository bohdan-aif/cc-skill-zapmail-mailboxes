# ZapMail Mailboxes

> A Claude Code skill for provisioning pre-warmed mailboxes via ZapMail and integrating with SmartLead

## What This Does

Provisions pre-warmed Google Workspace mailboxes through the ZapMail API and integrates them into SmartLead with deliverability-optimized settings. Handles the full workflow: AI-suggested domain discovery, mailbox creation, DNS verification, credential import, SmartLead account setup with warmup configuration, and optional campaign assignment. Mailboxes come pre-warmed (12+ weeks) and are ready for cold email from day one.

## Installation

```bash
git clone https://github.com/{{your_name}}-aif/cc-skill-zapmail-mailboxes.git ~/.claude/skills/zapmail-mailboxes
```

Then invoke with `/zapmail-mailboxes` in Claude Code.

## Prerequisites

- Python 3
- Access to ZapMail dashboard for domain purchases and credential exports

## Required API Keys

| Variable | Purpose |
|----------|---------|
| `ZAPMAIL_API_KEY` | ZapMail API for domain discovery and mailbox creation |
| `SMARTLEAD_API_KEY` | SmartLead API for adding email accounts |

## Usage Examples

```bash
# Find available domains
/zapmail-mailboxes "ai,automation,outreach"

# Check current status
/zapmail-mailboxes status

# Add exported credentials to SmartLead
/zapmail-mailboxes add-to-smartlead --csv credentials.csv --max-per-day 35
```

## License

MIT
