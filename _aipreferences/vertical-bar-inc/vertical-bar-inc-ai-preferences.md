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
    text: the Service uses large language models and other generative artificial intelligence models and tools
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://vertical.bar
  train_ai:
    stance: conditional
    text: (f) to improve Services and its other products and services, including the algorithms, models, and other content available on or through the Services
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Vertical Bar
provenance_date: '2026-11-10'
provider_name: Vertical Bar
provider_slug: vertical-bar-inc
slug: vertical-bar-inc-ai-preferences
source_date: '2026-11-10'
source_filename: vertical-bar-inc-ai-preferences.yml
source_heading: AI Preferences
source_page: https://vertical.bar/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Vertical Bar\naid: vertical-bar-inc\nurl: https://vertical.bar/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: (f) to improve Services and its other products and services, including the algorithms, models, and other\n    content available on or through the Services\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: the Service uses large language models and other generative artificial intelligence models and tools\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n\
  \  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://vertical.bar\n"
source_yaml_url: https://artifacts.apis.io/vertical-bar-inc/ai-preferences/vertical-bar-inc-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
summary_line: 2 quoted statements, read from Vertical Bar's own page on 2026-11-10.
synthetic: false
tags:
- Company
- NetSuite
- DevOps
- ERP
- Change Management
- Process Mining
- Configuration Management
- Manufacturing
---
