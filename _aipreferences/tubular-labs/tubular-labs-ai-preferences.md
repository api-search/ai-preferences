---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: (viii) bypass any measures Chartbeat may use to prevent or restrict access to the Services
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: AI Features may generate recommendations, predictions, classifications, or other outputs (“Outputs”) based on data and inputs provided by Customer.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://tubularlabs.com
  train_ai:
    stance: conditional
    text: Customer grants Chartbeat a non-exclusive license to use Inputs and Outputs solely as necessary to operate the Services, improve the AI Features in compliance with the AI Policy, and comply with applicable law.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Tubular Labs
provenance_date: '2026-11-10'
provider_name: Tubular Labs
provider_slug: tubular-labs
slug: tubular-labs-ai-preferences
source_date: '2026-11-10'
source_filename: tubular-labs-ai-preferences.yml
source_heading: AI Preferences
source_page: https://chartbeat.com/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Tubular Labs\naid: tubular-labs\nurl: https://chartbeat.com/terms/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: conditional\n  text: Customer grants Chartbeat a non-exclusive license to use Inputs and Outputs solely as necessary to operate\n    the Services, improve the AI Features in compliance with the AI Policy, and comply with applicable law.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: AI Features may generate recommendations, predictions, classifications, or other outputs (“Outputs”) based\n    on data and inputs provided by Customer.\nagent_onboarding:\n\
  \  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: (viii) bypass any measures Chartbeat may use to prevent or restrict access to the Services\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://tubularlabs.com\n"
source_yaml_url: https://artifacts.apis.io/tubular-labs/ai-preferences/tubular-labs-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Tubular Labs's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Video
- Social Media
- Analytics
- Creators
- Influencer
- Media
- Audiences
- Measurements
---
