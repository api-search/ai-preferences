---
api_specs:
- filename: sentiance-openapi-generated.yml
  format: yaml
  label: Sentiance API
  slug: sentiance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sentiance/openapi/_ae-authored/sentiance-openapi-generated.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: attempt to access any systems, programs or data of Sentiance to which no access is granted hereunder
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
    llms_txt_url: https://sentiance.com/llms.txt
    x-probed: https://sentiance.com
  train_ai:
    stance: conditional
    text: Sentiance has the worldwide, non-exclusive, irrevocable, perpetual, royalty-free and fully paid-up right to use these Data in aggregated and anonymized form only for its internal business and marketing purposes, which include building statistical models and profiles.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Sentiance
provenance_date: '2026-11-10'
provider_name: Sentiance
provider_slug: sentiance
slug: sentiance-ai-preferences
source_date: '2026-11-10'
source_filename: sentiance-ai-preferences.yml
source_heading: AI Preferences
source_page: https://sentiance.com/sdk-license-terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Sentiance\naid: sentiance\nurl: https://sentiance.com/sdk-license-terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: Sentiance has the worldwide, non-exclusive, irrevocable, perpetual, royalty-free and fully paid-up right\n    to use these Data in aggregated and anonymized form only for its internal business and marketing purposes, which\n    include building statistical models and profiles.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: attempt\
  \ to access any systems, programs or data of Sentiance to which no access is granted hereunder\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://sentiance.com/llms.txt\n  x-probed: https://sentiance.com\n"
source_yaml_url: https://artifacts.apis.io/sentiance/ai-preferences/sentiance-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Sentiance's own page on 2026-11-10.
synthetic: false
tags:
- Artificial Intelligence
- Behavioral-Intelligence
- Mobile
- Privacy
- On-Device
---
