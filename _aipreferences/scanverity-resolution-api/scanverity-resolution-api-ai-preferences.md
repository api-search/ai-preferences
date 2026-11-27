---
api_specs:
- filename: scanverity-resolution-api-resolution-assessments-api-openapi.yml
  format: yaml
  label: Scanverity Resolution API Resolution assessments API
  slug: scanverity-resolution-api-resolution-assessments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scanverity-resolution-api/openapi/scanverity-resolution-api-resolution-assessments-api-openapi.yml
- filename: scanverity-resolution-api-resolution-usage-api-openapi.yml
  format: yaml
  label: Scanverity Resolution API Resolution usage API
  slug: scanverity-resolution-api-resolution-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scanverity-resolution-api/openapi/scanverity-resolution-api-resolution-usage-api-openapi.yml
- filename: scanverity-resolution-api-webhook-endpoints-api-openapi.yml
  format: yaml
  label: Scanverity Resolution API Webhook endpoints API
  slug: scanverity-resolution-api-webhook-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scanverity-resolution-api/openapi/scanverity-resolution-api-webhook-endpoints-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: 'You must: honour 429 responses and Retry-After with backoff; use idempotency mechanisms for retries rather than duplicating requests; and not circumvent rate limits or metering'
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
    llms_txt_url: https://scanverity.com/llms.txt
    x-probed: https://www.scanverity.com
  train_ai:
    stance: prohibited
    text: or use them to build or train a competing dataset or service.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Scanverity Resolution API
provenance_date: '2026-11-10'
provider_name: Scanverity Resolution API
provider_slug: scanverity-resolution-api
slug: scanverity-resolution-api-ai-preferences
source_date: '2026-11-10'
source_filename: scanverity-resolution-api-ai-preferences.yml
source_heading: AI Preferences
source_page: https://scanverity.com/en/legal/resolution-api-addendum
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Scanverity Resolution API\naid: scanverity-resolution-api\nurl: https://scanverity.com/en/legal/resolution-api-addendum\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: or use them to build or train a competing dataset or service.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: 'You must: honour 429 responses and Retry-After with backoff; use idempotency mechanisms for retries rather\n    than duplicating requests; and not circumvent rate limits\
  \ or metering'\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://scanverity.com/llms.txt\n  x-probed: https://www.scanverity.com\n"
source_yaml_url: https://artifacts.apis.io/scanverity-resolution-api/ai-preferences/scanverity-resolution-api-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Scanverity Resolution API's own page on 2026-11-10.
synthetic: false
tags:
- Prediction Markets
- Resolution Risk
- Market Intelligence
- Due Diligence
- Webhook
- OpenAPI
- Fintech
- Risk Analytics
- Polymarket
- Event Contracts
---
