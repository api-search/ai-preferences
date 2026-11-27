---
api_specs:
- filename: carchat-io-dealers-api-openapi.yml
  format: yaml
  label: CarChat Dealers API
  slug: carchat-io-dealers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carchat-io/openapi/carchat-io-dealers-api-openapi.yml
- filename: carchat-io-inventory-api-openapi.yml
  format: yaml
  label: CarChat Inventory API
  slug: carchat-io-inventory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carchat-io/openapi/carchat-io-inventory-api-openapi.yml
- filename: carchat-io-lead-api-openapi.yml
  format: yaml
  label: CarChat Lead API
  slug: carchat-io-lead-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carchat-io/openapi/carchat-io-lead-api-openapi.yml
- filename: carchat-io-segments-api-openapi.yml
  format: yaml
  label: CarChat Segments API
  slug: carchat-io-segments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carchat-io/openapi/carchat-io-segments-api-openapi.yml
- filename: carchat-io-vehicles-api-openapi.yml
  format: yaml
  label: CarChat Vehicles API
  slug: carchat-io-vehicles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carchat-io/openapi/carchat-io-vehicles-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: We may block traffic that looks like abuse.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: An assistant may submit an inquiry for you only with your explicit consent in that conversation.
  signals:
    ai_txt_url: https://carchat.io/ai.txt
    aipref_header: false
    content_signals: false
    llms_txt_url: https://carchat.io/llms.txt
    x-probed: https://carchat.io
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
name: CarChat
provenance_date: '2026-11-09'
provider_name: CarChat
provider_slug: carchat-io
slug: carchat-io-ai-preferences
source_date: '2026-11-09'
source_filename: carchat-io-ai-preferences.yml
source_heading: AI Preferences
source_page: https://carchat.io/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: CarChat\naid: carchat-io\nurl: https://carchat.io/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: An assistant may submit an inquiry for you only with your explicit consent in that conversation.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: We may block traffic that looks like abuse.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: https://carchat.io/ai.txt\n\
  \  llms_txt_url: https://carchat.io/llms.txt\n  x-probed: https://carchat.io\n"
source_yaml_url: https://artifacts.apis.io/carchat-io/ai-preferences/carchat-io-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from CarChat's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Marketplace
- Automotive
- Artificial Intelligence
- OpenAPI
---
