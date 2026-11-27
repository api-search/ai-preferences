---
claim_count: 1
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
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://en.asilla.com
  train_ai:
    stance: conditional
    text: We may convert all or part of the original information into a format that cannot be matched with such information (e.g., a list of numbers, etc.) and have an AI system operated by us (hereinafter referred to as "AI System") learn or utilize such AI System.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Asilla
provenance_date: '2026-11-09'
provider_name: Asilla
provider_slug: asilla
slug: asilla-ai-preferences
source_date: '2026-11-09'
source_filename: asilla-ai-preferences.yml
source_heading: AI Preferences
source_page: https://en.asilla.com/termsofservice
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Asilla\naid: asilla\nurl: https://en.asilla.com/termsofservice\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: We may convert all or part of the original information into a format that cannot be matched with such information\n    (e.g., a list of numbers, etc.) and have an AI system operated by us (hereinafter referred to as \"AI System\")\n    learn or utilize such AI System.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n\
  \  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://en.asilla.com\n"
source_yaml_url: https://artifacts.apis.io/asilla/ai-preferences/asilla-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from Asilla's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Behavior-Recognition
- Security
- Video Analytics
---
