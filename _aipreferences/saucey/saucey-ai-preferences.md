---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: No Agent may access, use, or interact with the Services unless authorized to do so by Saucey in writing.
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
    x-probed: https://saucey.com
  train_ai:
    stance: prohibited
    text: in no event for the purpose of training, developing, improving, or fine-tuning any machine learning or artificial intelligence system, tool, model or technology.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Saucey
provenance_date: '2026-11-10'
provider_name: Saucey
provider_slug: saucey
slug: saucey-ai-preferences
source_date: '2026-11-10'
source_filename: saucey-ai-preferences.yml
source_heading: AI Preferences
source_page: https://saucey.com/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Saucey\naid: saucey\nurl: https://saucey.com/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: in no event for the purpose of training, developing, improving, or fine-tuning any machine learning or artificial\n    intelligence system, tool, model or technology.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: No Agent may access, use, or interact with the Services unless authorized to do so by Saucey in writing.\nagent_purchases:\n\
  \  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://saucey.com\n"
source_yaml_url: https://artifacts.apis.io/saucey/ai-preferences/saucey-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Saucey's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Alcohol Delivery
- On-Demand Delivery
- E-Commerce
- Logistics
- Consumer
- Marketplace
- Alcohol
- Delivery
- On-Demand
---
