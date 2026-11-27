---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use any robot, spider, or other automatic device, process, or means to access Service for any purpose, including monitoring or copying any of the material on Service.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: You grant New Item Co. the right to use, process, and display Input solely to the extent necessary to provide, secure, and support the Service.
  signals:
    ai_txt_url: null
    aipref_header: null
    content_signals: null
    llms_txt_url: null
    x-probed: https://item.app
  train_ai:
    stance: conditional
    text: We do not use your Input or your customer data to train artificial-intelligence models for the benefit of other customers unless you have expressly agreed in writing.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Item
provenance_date: '2026-11-09'
provider_name: Item
provider_slug: item
slug: item-ai-preferences
source_date: '2026-11-09'
source_filename: item-ai-preferences.yml
source_heading: AI Preferences
source_page: https://item.app/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Item\naid: item\nurl: https://item.app/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: conditional\n  text: We do not use your Input or your customer data to train artificial-intelligence models for the benefit of\n    other customers unless you have expressly agreed in writing.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: You grant New Item Co. the right to use, process, and display Input solely to the extent necessary to provide,\n    secure, and support the Service.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n\
  \  stance: prohibited\n  text: Use any robot, spider, or other automatic device, process, or means to access Service for any purpose, including\n    monitoring or copying any of the material on Service.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: null\n  content_signals: null\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://item.app\n"
source_yaml_url: https://artifacts.apis.io/item/ai-preferences/item-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Item's own page on 2026-11-09.
synthetic: false
tags:
- Company
- CRM
- Artificial Intelligence
- AI Agents
- Sales
- Customer Service
- Y Combinator
---
