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
    llms_txt_url: https://de.holy.com/llms.txt
    x-probed: https://de.holy.com
  train_ai:
    stance: prohibited
    text: Insbesondere die Nutzung zum Zweck des Text- und Data Mining ist nicht gestattet, wir behalten uns diese Nutzung ausdrücklich vor.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: HOLY
provenance_date: '2026-11-09'
provider_name: HOLY
provider_slug: holy
slug: holy-ai-preferences
source_date: '2026-11-09'
source_filename: holy-ai-preferences.yml
source_heading: AI Preferences
source_page: https://de.holy.com/policies/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: HOLY\naid: holy\nurl: https://de.holy.com/policies/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: prohibited\n  text: Insbesondere die Nutzung zum Zweck des Text- und Data Mining ist nicht gestattet, wir behalten uns diese\n    Nutzung ausdrücklich vor.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url:\
  \ null\n  llms_txt_url: https://de.holy.com/llms.txt\n  x-probed: https://de.holy.com\n"
source_yaml_url: https://artifacts.apis.io/holy/ai-preferences/holy-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from HOLY's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Consumer
- Beverages
- Direct to Consumer
- E-Commerce
- Agentic Commerce
- Shopify
- Germany
---
