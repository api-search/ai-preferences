---
api_specs:
- filename: cashflo-ingest-api-openapi.yml
  format: yaml
  label: CashFlo Ingest API
  slug: cashflo-ingest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cashflo/openapi/cashflo-ingest-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: (ix) to spam, phish, pharm, pretext, spider, crawl, or scrape;
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.cashflo.io
  train_ai:
    stance: unstated
    text: null
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: CashFlo
provenance_date: '2026-11-09'
provider_name: CashFlo
provider_slug: cashflo
slug: cashflo-ai-preferences
source_date: '2026-11-09'
source_filename: cashflo-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.cashflo.io/tnc/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: CashFlo\naid: cashflo\nurl: https://www.cashflo.io/tnc/terms-of-use\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: (ix) to spam, phish, pharm, pretext, spider, crawl, or scrape;\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.cashflo.io\n"
source_yaml_url: https://artifacts.apis.io/cashflo/ai-preferences/cashflo-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from CashFlo's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Fintech
- Accounts Payable
- Payments
- Working Capital
- Supply Chain Finance
- ERP Integration
- Compliance
- India
---
