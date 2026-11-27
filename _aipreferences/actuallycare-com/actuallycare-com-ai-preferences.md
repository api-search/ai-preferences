---
api_specs:
- filename: actuallycare-com-v1-openapi.json
  format: json
  label: ActuallyCare API V1 API
  slug: actuallycare-api-v1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/actuallycare-com/openapi/_original/actuallycare-com-v1-openapi.json
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use automated scripts to collect information or interact with the Services
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: Using Your Data to power AI features you enable (such as CareStatus insights)
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://actuallycare.com/llms.txt
    x-probed: https://actuallycare.com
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
name: ActuallyCare
provenance_date: '2026-11-09'
provider_name: ActuallyCare
provider_slug: actuallycare-com
slug: actuallycare-com-ai-preferences
source_date: '2026-11-09'
source_filename: actuallycare-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://actuallycare.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: ActuallyCare\naid: actuallycare-com\nurl: https://actuallycare.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: Using Your Data to power AI features you enable (such as CareStatus insights)\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use automated scripts to collect information or interact with the Services\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url:\
  \ null\n  llms_txt_url: https://actuallycare.com/llms.txt\n  x-probed: https://actuallycare.com\n"
source_yaml_url: https://artifacts.apis.io/actuallycare-com/ai-preferences/actuallycare-com-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from ActuallyCare's own page on 2026-11-09.
synthetic: false
tags:
- Real Estate CRM
- AI Assistant
- Deal Tracking
- Partner Network
---
