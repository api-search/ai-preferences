---
api_specs:
- filename: buyrecord-app-keys-api-openapi.yml
  format: yaml
  label: BuyRecord Keys API
  slug: buyrecord-app-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/buyrecord-app/openapi/buyrecord-app-keys-api-openapi.yml
- filename: buyrecord-app-merchants-api-openapi.yml
  format: yaml
  label: BuyRecord Merchants API
  slug: buyrecord-app-merchants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/buyrecord-app/openapi/buyrecord-app-merchants-api-openapi.yml
- filename: buyrecord-app-outcomes-api-openapi.yml
  format: yaml
  label: BuyRecord Outcomes API
  slug: buyrecord-app-outcomes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/buyrecord-app/openapi/buyrecord-app-outcomes-api-openapi.yml
- filename: buyrecord-app-products-api-openapi.yml
  format: yaml
  label: BuyRecord Products API
  slug: buyrecord-app-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/buyrecord-app/openapi/buyrecord-app-products-api-openapi.yml
- filename: buyrecord-app-stays-api-openapi.yml
  format: yaml
  label: BuyRecord Stays API
  slug: buyrecord-app-stays-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/buyrecord-app/openapi/buyrecord-app-stays-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: When you allow an assistant to report purchases for you, these terms apply to what it submits on your behalf.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: You can use BuyRecord through AI assistants such as ChatGPT or Muse.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://buyrecord.app/llms.txt
    x-probed: https://buyrecord.app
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
name: BuyRecord
provenance_date: '2026-11-09'
provider_name: BuyRecord
provider_slug: buyrecord-app
slug: buyrecord-app-ai-preferences
source_date: '2026-11-09'
source_filename: buyrecord-app-ai-preferences.yml
source_heading: AI Preferences
source_page: https://buyrecord.app/terms.html
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: BuyRecord\naid: buyrecord-app\nurl: https://buyrecord.app/terms.html\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: You can use BuyRecord through AI assistants such as ChatGPT or Muse.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: When you allow an assistant to report purchases for you, these terms apply to what it submits on your behalf.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n\
  \  ai_txt_url: null\n  llms_txt_url: https://buyrecord.app/llms.txt\n  x-probed: https://buyrecord.app\n"
source_yaml_url: https://artifacts.apis.io/buyrecord-app/ai-preferences/buyrecord-app-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from BuyRecord's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- E-Commerce
- Data
- Shopping
- Analytics
---
