---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: including scraping or abusing the public embed API or MCP interface.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: Some features, such as AI-assisted title generation and the MCP task interface, send board content to a third-party AI inference provider for processing.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://cawcus.dev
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
name: Cawcus
provenance_date: '2026-11-09'
provider_name: Cawcus
provider_slug: cawcus-dev
slug: cawcus-dev-ai-preferences
source_date: '2026-11-09'
source_filename: cawcus-dev-ai-preferences.yml
source_heading: AI Preferences
source_page: https://cawcus.dev/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Cawcus\naid: cawcus-dev\nurl: https://cawcus.dev/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Some features, such as AI-assisted title generation and the MCP task interface, send board content to a\n    third-party AI inference provider for processing.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: including scraping or abusing the public embed API or MCP interface.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header:\
  \ false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://cawcus.dev\n"
source_yaml_url: https://artifacts.apis.io/cawcus-dev/ai-preferences/cawcus-dev-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from Cawcus's own page on 2026-11-09.
synthetic: false
tags:
- Feedback
- Artificial Intelligence
- Product Management
- Software-as-a-Service
- Collaboration
---
