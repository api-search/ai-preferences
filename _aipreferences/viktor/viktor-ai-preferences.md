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
    stance: conditional
    text: Customer hereby consents to Provider's access to, use, reproduction, processing, transmission, storage, and disclosure of Customer Data solely as necessary to provide, maintain, support, secure, and improve the Service
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: https://viktor.com/llms.txt
    x-probed: https://viktor.com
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
name: Viktor
provenance_date: '2026-11-10'
provider_name: Viktor
provider_slug: viktor
slug: viktor-ai-preferences
source_date: '2026-11-10'
source_filename: viktor-ai-preferences.yml
source_heading: AI Preferences
source_page: https://app.viktor.com/tos
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Viktor\naid: viktor\nurl: https://app.viktor.com/tos\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: Customer hereby consents to Provider's access to, use, reproduction, processing, transmission, storage,\n    and disclosure of Customer Data solely as necessary to provide, maintain, support, secure, and improve the Service\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header:\
  \ false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://viktor.com/llms.txt\n  x-probed: https://viktor.com\n"
source_yaml_url: https://artifacts.apis.io/viktor/ai-preferences/viktor-ai-preferences.yml
stated_fields:
- ai_use
summary_line: 1 quoted statement, read from Viktor's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Cloud Saas
- Artificial Intelligence
- AI Agents
- Automation
- Slack
- Microsoft Teams
- Productivity
- Workflows
---
