---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Customers and integrations must send Servd only the minimum information needed for the order and must not send card numbers, CVV codes, passwords, one-time codes, or unrelated conversation content.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: conditional
    text: The order is created only after the customer confirms a server-priced cart.
  ai_use:
    stance: allowed
    text: A customer may ask an AI assistant or connected integration to place an order.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: https://getservd.me/llms.txt
    x-probed: https://getservd.me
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
name: getservd-me
provenance_date: '2026-11-09'
provider_name: getservd-me
provider_slug: getservd-me
slug: getservd-me-ai-preferences
source_date: '2026-11-09'
source_filename: getservd-me-ai-preferences.yml
source_heading: AI Preferences
source_page: https://getservd.me/en/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: getservd-me\naid: getservd-me\nurl: https://getservd.me/en/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: A customer may ask an AI assistant or connected integration to place an order.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Customers and integrations must send Servd only the minimum information needed for the order and must not\n    send card numbers, CVV codes, passwords, one-time codes, or unrelated conversation content.\nagent_purchases:\n\
  \  stance: conditional\n  text: The order is created only after the customer confirms a server-priced cart.\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://getservd.me/llms.txt\n  x-probed: https://getservd.me\n"
source_yaml_url: https://artifacts.apis.io/getservd-me/ai-preferences/getservd-me-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
- agent_purchases
summary_line: 3 quoted statements, read from getservd-me's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Food Tech
- Commerce
- Software-as-a-Service
- Restaurant
---
