---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Scrape or collect data without authorization
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: Access AI-powered workflow generation features
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://specway.com/llms.txt
    x-probed: https://specway.com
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
name: Specway
provenance_date: '2026-11-10'
provider_name: Specway
provider_slug: specway
slug: specway-ai-preferences
source_date: '2026-11-10'
source_filename: specway-ai-preferences.yml
source_heading: AI Preferences
source_page: https://specway.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Specway\naid: specway\nurl: https://specway.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Access AI-powered workflow generation features\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Scrape or collect data without authorization\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://specway.com/llms.txt\n  x-probed: https://specway.com\n"
source_yaml_url: https://artifacts.apis.io/specway/ai-preferences/specway-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from Specway's own page on 2026-11-10.
synthetic: false
tags:
- API Documentation
- Developer Tools
- AI Integration
- Interactive Docs
- OpenAPI
---
