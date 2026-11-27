---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: using automated means, such as bots, to gain access to or use the Services.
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
    x-probed: https://www.chordcommerce.com
  train_ai:
    stance: allowed
    text: to train, fine tune, and otherwise enhance the accuracy and performance of generative AI models used to deliver the Services.
  train_genai:
    stance: allowed
    text: to train, fine tune, and otherwise enhance the accuracy and performance of generative AI models used to deliver the Services.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Chord
provenance_date: '2026-11-09'
provider_name: Chord
provider_slug: chord-commerce
slug: chord-commerce-ai-preferences
source_date: '2026-11-09'
source_filename: chord-commerce-ai-preferences.yml
source_heading: AI Preferences
source_page: https://chordcommerce.com/legal/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Chord\naid: chord-commerce\nurl: https://chordcommerce.com/legal/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: allowed\n  text: to train, fine tune, and otherwise enhance the accuracy and performance of generative AI models used to\n    deliver the Services.\ntrain_genai:\n  stance: allowed\n  text: to train, fine tune, and otherwise enhance the accuracy and performance of generative AI models used to\n    deliver the Services.\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: using automated means,\
  \ such as bots, to gain access to or use the Services.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.chordcommerce.com\n"
source_yaml_url: https://artifacts.apis.io/chord-commerce/ai-preferences/chord-commerce-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_actions
summary_line: 3 quoted statements, read from Chord's own page on 2026-11-09.
synthetic: false
tags:
- Commerce
- Composable Commerce
- Headless Commerce
- Order Management
- OMS
- Customer Data Platform
- CDP
- Event Tracking
- Commerce Analytics
- Customer Lifetime Value
- AI Agents
- Commerce Copilot
- Solidus
- Spree
- Ruby on Rails
- Shopify
- Direct to Consumer
---
