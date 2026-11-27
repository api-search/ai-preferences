---
api_specs:
- filename: palmetto-bem-api-openapi.yml
  format: yaml
  label: Palmetto Bem API
  slug: palmetto-bem-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/palmetto/openapi/palmetto-bem-api-openapi.yml
- filename: palmetto-health-api-openapi.yml
  format: yaml
  label: Palmetto Health API
  slug: palmetto-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/palmetto/openapi/palmetto-health-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: User will not (a) access or use the Palmetto Platform or any portion thereof for any purpose or in any manner other than as expressly permitted under this Agreement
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
    x-probed: https://palmetto.com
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
name: Palmetto
provenance_date: '2026-11-10'
provider_name: Palmetto
provider_slug: palmetto
slug: palmetto-ai-preferences
source_date: '2026-11-10'
source_filename: palmetto-ai-preferences.yml
source_heading: AI Preferences
source_page: https://palmetto.com/legal/terms-and-conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Palmetto\naid: palmetto\nurl: https://palmetto.com/legal/terms-and-conditions\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: User will not (a) access or use the Palmetto Platform or any portion thereof for any purpose or in any manner\n    other than as expressly permitted under this Agreement\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals:\
  \ false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://palmetto.com\n"
source_yaml_url: https://artifacts.apis.io/palmetto/ai-preferences/palmetto-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Palmetto's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Clean Energy
- Solar
- Energy
- Building Energy Modeling
- Home Energy
- Financing
- Sustainability
---
