---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: allowed
    text: The assistant acts for you. Bookings, cancellations and changes it makes on your account are yours, as if you made them in the portal.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: conditional
    text: The assistant always shows you the price and details and asks for your confirmation before booking.
  ai_use:
    stance: allowed
    text: You can connect your BYB account to an AI assistant such as ChatGPT or Claude.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://byb.delivery/llms.txt
    x-probed: https://byb.delivery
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
name: Big Yellow Box Delivery
provenance_date: '2026-11-09'
provider_name: Big Yellow Box Delivery
provider_slug: byb-delivery
slug: byb-delivery-ai-preferences
source_date: '2026-11-09'
source_filename: byb-delivery-ai-preferences.yml
source_heading: AI Preferences
source_page: https://byb.delivery/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Big Yellow Box Delivery\naid: byb-delivery\nurl: https://byb.delivery/terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: You can connect your BYB account to an AI assistant such as ChatGPT or Claude.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: allowed\n  text: The assistant acts for you. Bookings, cancellations and changes it makes on your account are yours, as if\n    you made them in the portal.\nagent_purchases:\n  stance: conditional\n  text: The assistant\
  \ always shows you the price and details and asks for your confirmation before booking.\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://byb.delivery/llms.txt\n  x-probed: https://byb.delivery\n"
source_yaml_url: https://artifacts.apis.io/byb-delivery/ai-preferences/byb-delivery-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
- agent_purchases
summary_line: 3 quoted statements, read from Big Yellow Box Delivery's own page on 2026-11-09.
synthetic: false
tags:
- Logistics
- Delivery
- Ghana
- Couriers
- Business
---
