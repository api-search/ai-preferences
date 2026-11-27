---
api_specs:
- filename: arbitron-app-account-api-openapi.yml
  format: yaml
  label: Arbitron Account API
  slug: arbitron-app-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arbitron-app/openapi/arbitron-app-account-api-openapi.yml
- filename: arbitron-app-funding-api-openapi.yml
  format: yaml
  label: Arbitron Funding API
  slug: arbitron-app-funding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arbitron-app/openapi/arbitron-app-funding-api-openapi.yml
- filename: arbitron-app-platform-api-openapi.yml
  format: yaml
  label: Arbitron Platform API
  slug: arbitron-app-platform-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arbitron-app/openapi/arbitron-app-platform-api-openapi.yml
- filename: arbitron-app-reference-data-api-openapi.yml
  format: yaml
  label: Arbitron Reference data API
  slug: arbitron-app-reference-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arbitron-app/openapi/arbitron-app-reference-data-api-openapi.yml
- filename: arbitron-app-spreads-api-openapi.yml
  format: yaml
  label: Arbitron Spreads API
  slug: arbitron-app-spreads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arbitron-app/openapi/arbitron-app-spreads-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Your connected exchange accounts must be used exclusively with Arbitron.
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
    llms_txt_url: https://arbitron.app/llms.txt
    x-probed: https://arbitron.app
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
name: Arbitron
provenance_date: '2026-11-09'
provider_name: Arbitron
provider_slug: arbitron-app
slug: arbitron-app-ai-preferences
source_date: '2026-11-09'
source_filename: arbitron-app-ai-preferences.yml
source_heading: AI Preferences
source_page: https://arbitron.app/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Arbitron\naid: arbitron-app\nurl: https://arbitron.app/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Your connected exchange accounts must be used exclusively with Arbitron.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://arbitron.app/llms.txt\n  x-probed: https://arbitron.app\n"
source_yaml_url: https://artifacts.apis.io/arbitron-app/ai-preferences/arbitron-app-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Arbitron's own page on 2026-11-09.
synthetic: false
tags:
- Cryptocurrency
- Arbitrage
- Finance
- Platform
---
