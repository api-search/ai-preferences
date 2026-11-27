---
api_specs:
- filename: southendonsea-southend-now-api-openapi.yml
  format: yaml
  label: SouthendOnSea.city Southend Now API
  slug: southendonsea-southend-now-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/southendonsea/openapi/southendonsea-southend-now-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Do not use automated submissions, false identities or another person's contact details.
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
    content_signals: true
    llms_txt_url: https://southendonsea.city/llms.txt
    x-probed: https://southendonsea.city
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
name: SouthendOnSea.city
provenance_date: '2026-11-10'
provider_name: SouthendOnSea.city
provider_slug: southendonsea
slug: southendonsea-ai-preferences
source_date: '2026-11-10'
source_filename: southendonsea-ai-preferences.yml
source_heading: AI Preferences
source_page: https://southendonsea.city/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: SouthendOnSea.city\naid: southendonsea\nurl: https://southendonsea.city/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Do not use automated submissions, false identities or another person's contact details.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://southendonsea.city/llms.txt\n\
  \  x-probed: https://southendonsea.city\n"
source_yaml_url: https://artifacts.apis.io/southendonsea/ai-preferences/southendonsea-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from SouthendOnSea.city's own page on 2026-11-10.
synthetic: false
tags:
- Open Data
- Southend-on-Sea
- Weather
- Environment
- local data
---
