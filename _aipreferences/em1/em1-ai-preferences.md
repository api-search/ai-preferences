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
    content_signals: true
    llms_txt_url: null
    x-probed: https://em1.com
  train_ai:
    stance: prohibited
    text: All data is protected from model training and EM1 will never use your data without consent.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: EM1
provenance_date: '2026-11-09'
provider_name: EM1
provider_slug: em1
slug: em1-ai-preferences
source_date: '2026-11-09'
source_filename: em1-ai-preferences.yml
source_heading: AI Preferences
source_page: https://em1.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: EM1\naid: em1\nurl: https://em1.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: All data is protected from model training and EM1 will never use your data without consent.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://em1.com\n"
source_yaml_url: https://artifacts.apis.io/em1/ai-preferences/em1-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from EM1's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Emergency Management
- AI Tools
- Safety
- Compliance
---
