---
api_specs:
- filename: collective2-autotrade-api-openapi.yml
  format: yaml
  label: Collective2 Autotrade API
  slug: collective2-autotrade-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/collective2/openapi/collective2-autotrade-api-openapi.yml
- filename: collective2-general-api-openapi.yml
  format: yaml
  label: Collective2 General API
  slug: collective2-general-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/collective2/openapi/collective2-general-api-openapi.yml
- filename: collective2-strategies-api-openapi.yml
  format: yaml
  label: Collective2 Strategies API
  slug: collective2-strategies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/collective2/openapi/collective2-strategies-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: conditional
    text: use bots, scripts, or other automated means to access the Service in a manner that burdens or disrupts it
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
    llms_txt_url: https://collective2.com/llms.txt
    x-probed: https://collective2.com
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
name: Collective2
provenance_date: '2026-11-09'
provider_name: Collective2
provider_slug: collective2
slug: collective2-ai-preferences
source_date: '2026-11-09'
source_filename: collective2-ai-preferences.yml
source_heading: AI Preferences
source_page: https://collective2.com/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Collective2\naid: collective2\nurl: https://collective2.com/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: use bots, scripts, or other automated means to access the Service in a manner that burdens or disrupts it\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://collective2.com/llms.txt\n\
  \  x-probed: https://collective2.com\n"
source_yaml_url: https://artifacts.apis.io/collective2/ai-preferences/collective2-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Collective2's own page on 2026-11-09.
synthetic: false
tags:
- Finance
- Trading
- Marketplace
- Investment
---
