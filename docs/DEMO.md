# Demo

```bash
node bin/email-template-doctor.js examples/good.json --profile strict
```

Expected result: grade A.

```bash
node bin/email-template-doctor.js examples/bad.json --format markdown
```

Expected result: findings for missing plain text, unsafe links, sensitive placeholders, missing unsubscribe/preference link, and accessibility issues.
