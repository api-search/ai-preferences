---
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
    text: Certain Services may include artificial intelligence or machine learning-enabled features, functionalities, or capabilities (“AI Features”).
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://chartbeat.com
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
name: Chartbeat
provenance_date: '2026-11-09'
provider_name: Chartbeat
provider_slug: chartbeat
slug: chartbeat-ai-preferences
source_date: '2026-11-09'
source_filename: chartbeat-ai-preferences.yml
source_heading: AI Preferences
source_page: https://chartbeat.com/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Chartbeat\naid: chartbeat\nurl: https://chartbeat.com/terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: conditional\n  text: Customer grants Chartbeat a non-exclusive license to use Inputs and Outputs solely as necessary to operate\n    the Services, improve the AI Features in compliance with the AI Policy, and comply with applicable law.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Certain Services may include artificial intelligence or machine learning-enabled features, functionalities,\n    or capabilities (“AI Features”).\nagent_onboarding:\n\
  \  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://chartbeat.com\n"
source_yaml_url: https://artifacts.apis.io/chartbeat/ai-preferences/chartbeat-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
summary_line: 2 quoted statements, read from Chartbeat's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Software-as-a-Service
- Analytics
- Content Analytics
- Real-Time Analytics
- Audience Engagement
- Publishing
- Media
- Web Analytics
- Video Analytics
---
