---
api_specs:
- filename: ozan-soft-gender-inference-api-openapi.yml
  format: yaml
  label: Ozan Soft Gender inference API
  slug: ozan-soft-gender-inference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ozan-soft/openapi/ozan-soft-gender-inference-api-openapi.yml
- filename: ozan-soft-phone-api-openapi.yml
  format: yaml
  label: Ozan Soft Phone API
  slug: ozan-soft-phone-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ozan-soft/openapi/ozan-soft-phone-api-openapi.yml
- filename: ozan-soft-quota-api-openapi.yml
  format: yaml
  label: Ozan Soft Quota API
  slug: ozan-soft-quota-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ozan-soft/openapi/ozan-soft-quota-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: unstated
    text: null
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: Automated inference, including AI-assisted processing where offered, runs on a private GenderAPI-operated AI server
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.genderapi.io/llms.txt
    x-probed: https://www.genderapi.io
  train_ai:
    stance: prohibited
    text: query inputs are not sent to a third-party AI provider, used for model training or retained in AI logs.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Ozan Soft
provenance_date: '2026-11-10'
provider_name: Ozan Soft
provider_slug: ozan-soft
slug: ozan-soft-ai-preferences
source_date: '2026-11-10'
source_filename: ozan-soft-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.genderapi.io/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Ozan Soft\naid: ozan-soft\nurl: https://www.genderapi.io/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: query inputs are not sent to a third-party AI provider, used for model training or retained in AI logs.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Automated inference, including AI-assisted processing where offered, runs on a private GenderAPI-operated\n    AI server\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header:\
  \ false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.genderapi.io/llms.txt\n  x-probed: https://www.genderapi.io\n"
source_yaml_url: https://artifacts.apis.io/ozan-soft/ai-preferences/ozan-soft-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
summary_line: 2 quoted statements, read from Ozan Soft's own page on 2026-11-10.
synthetic: false
tags:
- Data Enrichment
- Gender Detection
- Name Analysis
- Demographics
- Identity
- Marketing Data
- Developer API
- Phone Validation
---
