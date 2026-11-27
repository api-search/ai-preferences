---
api_specs:
- filename: factline-dev-free-api-openapi.yml
  format: yaml
  label: factline-dev Free API
  slug: factline-dev-free-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/factline-dev/openapi/factline-dev-free-api-openapi.yml
- filename: factline-dev-paid-x402-api-openapi.yml
  format: yaml
  label: factline-dev Paid (x402) API
  slug: factline-dev-paid-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/factline-dev/openapi/factline-dev-paid-x402-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: No automated scraping of the free tier beyond the published rate limits.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: allowed
    text: Agent access costs the listed USDC amount per request via the x402 protocol; requests that fail are not charged.
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://factline.dev/llms.txt
    x-probed: https://factline.dev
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
name: factline-dev
provenance_date: '2026-11-09'
provider_name: factline-dev
provider_slug: factline-dev
slug: factline-dev-ai-preferences
source_date: '2026-11-09'
source_filename: factline-dev-ai-preferences.yml
source_heading: AI Preferences
source_page: https://factline.dev/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: factline-dev\naid: factline-dev\nurl: https://factline.dev/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: No automated scraping of the free tier beyond the published rate limits.\nagent_purchases:\n  stance: allowed\n  text: Agent access costs the listed USDC amount per request via the x402 protocol; requests that fail are not\n    charged.\nsignals:\n  aipref_header: false\n  content_signals:\
  \ false\n  ai_txt_url: null\n  llms_txt_url: https://factline.dev/llms.txt\n  x-probed: https://factline.dev\n"
source_yaml_url: https://artifacts.apis.io/factline-dev/ai-preferences/factline-dev-ai-preferences.yml
stated_fields:
- agent_actions
- agent_purchases
summary_line: 2 quoted statements, read from factline-dev's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Finance
- Compliance
- KYB
---
