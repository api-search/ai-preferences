---
api_specs:
- filename: capchase-pay-api-openapi.yml
  format: yaml
  label: Capchase Pay API
  slug: capchase-pay-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/capchase/openapi/capchase-pay-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You may not use any data mining, robots, scraping, similar data gathering or extraction methods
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
    x-probed: https://www.capchase.com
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
name: Capchase
provenance_date: '2026-11-09'
provider_name: Capchase
provider_slug: capchase
slug: capchase-ai-preferences
source_date: '2026-11-09'
source_filename: capchase-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.capchase.com/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Capchase\naid: capchase\nurl: https://www.capchase.com/terms-of-use\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: You may not use any data mining, robots, scraping, similar data gathering or extraction methods\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.capchase.com\n"
source_yaml_url: https://artifacts.apis.io/capchase/ai-preferences/capchase-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Capchase's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Fintech
- Payments
- Embedded Finance
- Financing
- B2B SaaS
- Revenue Financing
- Buy Now Pay Later
- KYB
- Underwriting
---
