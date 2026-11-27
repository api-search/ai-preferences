---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: not to use any robot, spider or other automatic device, or manual process to monitor, extract, collect, harvest or copy the web pages or any data or data fields contained at the Content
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
    x-probed: https://home.paynearme.com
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
name: PayNearMe
provenance_date: '2026-11-10'
provider_name: PayNearMe
provider_slug: paynearme
slug: paynearme-ai-preferences
source_date: '2026-11-10'
source_filename: paynearme-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.paynearme.com/doc/bn_user/tos
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: PayNearMe\naid: paynearme\nurl: https://www.paynearme.com/doc/bn_user/tos\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: not to use any robot, spider or other automatic device, or manual process to monitor, extract, collect,\n    harvest or copy the web pages or any data or data fields contained at the Content\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n\
  \  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://home.paynearme.com\n"
source_yaml_url: https://artifacts.apis.io/paynearme/ai-preferences/paynearme-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from PayNearMe's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Fintech
- Payments
- Billing
- ACH
- Cash
- Digital Wallet
- Lending
- iGaming
- Webhook
---
