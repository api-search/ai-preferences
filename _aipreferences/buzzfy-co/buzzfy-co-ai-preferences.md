---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Buzzfy carries out the action only when the app returns that code, with nothing changed, and only once.
  agent_onboarding:
    stance: allowed
    text: You can create a Buzzfy account through a supported AI assistant connected to Buzzfy through our MCP connector
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: The Service also lets you connect third-party AI apps to your Buzzfy account, so they can read your Instagram data
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: https://buzzfy.co/llms.txt
    x-probed: https://buzzfy.co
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
name: Buzzfy
provenance_date: '2026-11-09'
provider_name: Buzzfy
provider_slug: buzzfy-co
slug: buzzfy-co-ai-preferences
source_date: '2026-11-09'
source_filename: buzzfy-co-ai-preferences.yml
source_heading: AI Preferences
source_page: https://buzzfy.co/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Buzzfy\naid: buzzfy-co\nurl: https://buzzfy.co/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: The Service also lets you connect third-party AI apps to your Buzzfy account, so they can read your Instagram\n    data\nagent_onboarding:\n  stance: allowed\n  text: You can create a Buzzfy account through a supported AI assistant connected to Buzzfy through our MCP connector\nagent_actions:\n  stance: conditional\n  text: Buzzfy carries out the action only when the app returns that code,\
  \ with nothing changed, and only once.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://buzzfy.co/llms.txt\n  x-probed: https://buzzfy.co\n"
source_yaml_url: https://artifacts.apis.io/buzzfy-co/ai-preferences/buzzfy-co-ai-preferences.yml
stated_fields:
- ai_use
- agent_onboarding
- agent_actions
summary_line: 3 quoted statements, read from Buzzfy's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Instagram
- Growth
- Analytics
- Social Media
---
