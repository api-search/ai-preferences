---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use the Service to build a competing product by systematically scraping or copying it.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: Pro may allow you to connect third-party AI assistants or tools (for example over MCP) to act with your Everway permissions.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://everway.ai/llms.txt
    x-probed: https://everway.ai
  train_ai:
    stance: prohibited
    text: We do not use Your Content to train machine-learning models.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Everway
provenance_date: '2026-11-09'
provider_name: Everway
provider_slug: everway-ai
slug: everway-ai-ai-preferences
source_date: '2026-11-09'
source_filename: everway-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://everway.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Everway\naid: everway-ai\nurl: https://everway.ai/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We do not use Your Content to train machine-learning models.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: Pro may allow you to connect third-party AI assistants or tools (for example over MCP) to act with your\n    Everway permissions.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use the Service to build a competing product by systematically scraping or copying it.\nagent_purchases:\n \
  \ stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://everway.ai/llms.txt\n  x-probed: https://everway.ai\n"
source_yaml_url: https://artifacts.apis.io/everway-ai/ai-preferences/everway-ai-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Everway's own page on 2026-11-09.
synthetic: false
tags:
- Travel
- Trip Management
- Email Forwarding
- Itinerary
- AI Assistant
---
