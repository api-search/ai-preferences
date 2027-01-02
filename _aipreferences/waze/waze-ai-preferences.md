---
api_specs:
- filename: waze-openapi-generated.yml
  format: yaml
  label: Waze API
  slug: waze-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/waze/openapi/_ae-authored/waze-openapi-generated.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use automated means to access Content from the Service;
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
    x-probed: https://waze.com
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
name: Waze
provenance_date: '2026-11-10'
provider_name: Waze
provider_slug: waze
slug: waze-ai-preferences
source_date: '2026-11-10'
source_filename: waze-ai-preferences.yml
source_heading: AI Preferences
source_page: https://support.google.com/waze/answer/12373727
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Waze\naid: waze\nurl: https://support.google.com/waze/answer/12373727\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use automated means to access Content from the Service;\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://waze.com\n"
source_yaml_url: https://artifacts.apis.io/waze/ai-preferences/waze-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Waze's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Mobility
- Navigation
- Maps
- Traffic
- Location
- Transportation
- Smart Cities
---
