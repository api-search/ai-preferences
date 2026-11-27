---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Assistant connections start read-only; a company owner may enable writes.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: Connecting an assistant is optional. Assistant connections start read-only; a company owner may enable writes.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://artificl.us
  train_ai:
    stance: prohibited
    text: We don't sell them, we don't use them to train AI models, and we don't access them except to run the service for you, at your request, or as the law requires.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: artificl-us
provenance_date: '2026-11-09'
provider_name: artificl-us
provider_slug: artificl-us
slug: artificl-us-ai-preferences
source_date: '2026-11-09'
source_filename: artificl-us-ai-preferences.yml
source_heading: AI Preferences
source_page: https://artificl.us/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: artificl-us\naid: artificl-us\nurl: https://artificl.us/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We don't sell them, we don't use them to train AI models, and we don't access them except to run the service\n    for you, at your request, or as the law requires.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: Connecting an assistant is optional. Assistant connections start read-only; a company owner may enable writes.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Assistant connections\
  \ start read-only; a company owner may enable writes.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://artificl.us\n"
source_yaml_url: https://artifacts.apis.io/artificl-us/ai-preferences/artificl-us-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from artificl-us's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Compliance
- Artificial Intelligence
- Document Tracking
- Small Business
---
