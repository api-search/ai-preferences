---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: You agree to use it within reasonable limits (no overload or abuse of the service).
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: Our AI assistant (Anthropic's Claude, with Google Gemini as a fallback) offers structured suggestions from your free text.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://bakeryos.io
  train_ai:
    stance: unstated
    text: You grant us a limited licence to process this data solely to provide the service.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: BakeryOS
provenance_date: '2026-11-09'
provider_name: BakeryOS
provider_slug: bakeryos-io
slug: bakeryos-io-ai-preferences
source_date: '2026-11-09'
source_filename: bakeryos-io-ai-preferences.yml
source_heading: AI Preferences
source_page: https://bakeryos.io/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: BakeryOS\naid: bakeryos-io\nurl: https://bakeryos.io/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: You grant us a limited licence to process this data solely to provide the service.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Our AI assistant (Anthropic's Claude, with Google Gemini as a fallback) offers structured suggestions from\n    your free text.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: You agree to use it within reasonable limits (no overload or abuse of the service).\nagent_purchases:\n\
  \  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://bakeryos.io\n"
source_yaml_url: https://artifacts.apis.io/bakeryos-io/ai-preferences/bakeryos-io-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from BakeryOS's own page on 2026-11-09.
synthetic: false
tags:
- Bakery
- Management
- Software-as-a-Service
- Mobile
- French
---
