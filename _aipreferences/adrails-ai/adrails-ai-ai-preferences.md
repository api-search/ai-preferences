---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: an AI client you connected to Adrails asks for it, with the access you granted that client
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: It can also be used from an AI client you connect to it (the Adrails MCP server).
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://adrails.ai/llms.txt
    x-probed: https://adrails.ai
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
name: Adrails
provenance_date: '2026-11-09'
provider_name: Adrails
provider_slug: adrails-ai
slug: adrails-ai-ai-preferences
source_date: '2026-11-09'
source_filename: adrails-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://adrails.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Adrails\naid: adrails-ai\nurl: https://adrails.ai/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: It can also be used from an AI client you connect to it (the Adrails MCP server).\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: an AI client you connected to Adrails asks for it, with the access you granted that client\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url:\
  \ null\n  llms_txt_url: https://adrails.ai/llms.txt\n  x-probed: https://adrails.ai\n"
source_yaml_url: https://artifacts.apis.io/adrails-ai/ai-preferences/adrails-ai-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from Adrails's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Advertising
- Marketing
- Shopify
- Paid Media
---
