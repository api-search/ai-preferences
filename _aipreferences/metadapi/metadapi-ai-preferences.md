---
api_specs:
- filename: metadapi-zipc-api-openapi.yml
  format: yaml
  label: Metadapi Zipc API
  slug: metadapi-zipc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/metadapi/openapi/metadapi-zipc-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You may not obtain or attempt to obtain any materials or information through any means not intentionally made available or provided for through the Metadapi Web Sites.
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
    x-probed: https://metadapi.com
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
name: Metadapi
provenance_date: '2026-11-10'
provider_name: Metadapi
provider_slug: metadapi
slug: metadapi-ai-preferences
source_date: '2026-11-10'
source_filename: metadapi-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.metadapi.com/Terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Metadapi\naid: metadapi\nurl: https://www.metadapi.com/Terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: You may not obtain or attempt to obtain any materials or information through any means not intentionally\n    made available or provided for through the Metadapi Web Sites.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url:\
  \ null\n  llms_txt_url: null\n  x-probed: https://metadapi.com\n"
source_yaml_url: https://artifacts.apis.io/metadapi/ai-preferences/metadapi-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Metadapi's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Data
- Reference
- JSON
---
