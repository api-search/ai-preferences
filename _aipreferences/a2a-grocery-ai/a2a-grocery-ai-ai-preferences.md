---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: No scraping beyond the published machine kit
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: conditional
    text: Item-level information, pricing, availability and ordering are available only to makers, brand owners, private label, distributors, importers, brokers, retail buyers and their authorized agents.
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: https://a2a-grocery.ai/llms.txt
    x-probed: https://a2a-grocery.ai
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
name: A2A Grocery
provenance_date: '2026-11-09'
provider_name: A2A Grocery
provider_slug: a2a-grocery-ai
slug: a2a-grocery-ai-ai-preferences
source_date: '2026-11-09'
source_filename: a2a-grocery-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://a2a-grocery.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: A2A Grocery\naid: a2a-grocery-ai\nurl: https://a2a-grocery.ai/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: No scraping beyond the published machine kit\nagent_purchases:\n  stance: conditional\n  text: Item-level information, pricing, availability and ordering are available only to makers, brand owners, private\n    label, distributors, importers, brokers, retail buyers and their authorized\
  \ agents.\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://a2a-grocery.ai/llms.txt\n  x-probed: https://a2a-grocery.ai\n"
source_yaml_url: https://artifacts.apis.io/a2a-grocery-ai/ai-preferences/a2a-grocery-ai-ai-preferences.yml
stated_fields:
- agent_actions
- agent_purchases
summary_line: 2 quoted statements, read from A2A Grocery's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Grocery
- Procurement
- Agents
- Marketplace
---
