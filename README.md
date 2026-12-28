# MartechStackApp Accessibility Gate

Stateless, zero-retention CI/CD pre-deploy gate for **W3C WCAG 2.2 Level AA**, **US Section 508**, and **EU EN 301 549** powered by [martechstackapp.com](https://martechstackapp.com).

## Usage

```yaml
name: Accessibility Gate
on: [pull_request]

jobs:
  wcag-audit:
    runs-on: ubuntu-latest
    steps:
      - name: Verify WCAG 2.2 AA & Section 508 Compliance
        uses: saurabhmshah/martechstackapp-gate@main
        with:
          url: 'https://your-app.com'
          api_key: \${{ secrets.MARTECHSTACKAPP_API_KEY }}
```

Get your stateless CI/CD API key at [martechstackapp.com](https://martechstackapp.com) (30-day 100% no-questions-asked refund guarantee).
