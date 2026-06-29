# email-template-doctor

[![CI](https://github.com/funnyhcat-dotcom/email-template-doctor/actions/workflows/ci.yml/badge.svg)](https://github.com/funnyhcat-dotcom/email-template-doctor/actions/workflows/ci.yml)
[![runtime](https://img.shields.io/badge/runtime-node%2018%2B-brightgreen)](https://nodejs.org/)
[![license](https://img.shields.io/badge/license-MIT-blue)](LICENSE)

`email-template-doctor` is a zero-dependency CLI that audits transactional and marketing email templates before they ship.

It checks for:

- subject and preheader quality
- plain-text fallback
- unsubscribe / preference-management links for marketing emails
- unsafe `javascript:` links and insecure `http://` links
- missing image alt text and tiny font sizes
- vague CTA copy like “click here”
- placeholder/sample-data mismatches
- accidental passwords, reset tokens, API keys, or other sensitive data in email content
- strict-mode sender, reply-to, support, privacy/footer, and locale metadata

## Quick start

```bash
npx email-template-doctor template.json --profile strict --fail-on-warning
```

## Input shape

```json
{
  "type": "marketing",
  "fromEmail": "team@example.com",
  "replyTo": "support@example.com",
  "subject": "New dashboard features are ready",
  "preheader": "See the reporting improvements now available.",
  "variables": ["firstName"],
  "html": "<p>Hello {{firstName}}</p><a href=\"https://example.com/preferences\">Manage preferences or unsubscribe</a>",
  "text": "Hello {{firstName}}. Manage preferences or unsubscribe: https://example.com/preferences"
}
```

## CLI

```text
email-template-doctor <template.json> [options]

Options:
  --profile <basic|strict>       Audit profile (default: basic)
  --format <text|json|markdown>  Output format (default: text)
  --fail-on-error                Exit non-zero when errors are found
  --fail-on-warning              Exit non-zero on warnings or errors
```

## Why people use it

Email bugs are embarrassing: missing plain text, broken unsubscribe links, inaccessible images, leaked reset tokens, or templates that still contain placeholder variables. This tool catches the common issues in CI before customers see them.

## Exit codes

- `0`: audit completed and passed selected failure mode
- `1`: audit completed but failed `--fail-on-error` or `--fail-on-warning`
- `2`: invalid CLI usage or unreadable/invalid JSON
