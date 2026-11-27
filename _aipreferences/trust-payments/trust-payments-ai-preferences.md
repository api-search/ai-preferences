---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You must not use any robot, spider, site search/retrieval application or other manual or automatic device to retrieve, index, “scrape,” “data mine” or in any way gather Website content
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
    content_signals: true
    llms_txt_url: https://www.trustpayments.com/llms.txt
    x-probed: https://www.trustpayments.com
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
name: Trust Payments
provenance_date: '2026-11-10'
provider_name: Trust Payments
provider_slug: trust-payments
slug: trust-payments-ai-preferences
source_date: '2026-11-10'
source_filename: trust-payments-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.trustpayments.com/terms-of-use/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Trust Payments\naid: trust-payments\nurl: https://www.trustpayments.com/terms-of-use/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: You must not use any robot, spider, site search/retrieval application or other manual or automatic device\n    to retrieve, index, “scrape,” “data mine” or in any way gather Website content\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header:\
  \ false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://www.trustpayments.com/llms.txt\n  x-probed: https://www.trustpayments.com\n"
source_yaml_url: https://artifacts.apis.io/trust-payments/ai-preferences/trust-payments-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Trust Payments's own page on 2026-11-10.
synthetic: false
tags:
- Payments
- United Kingdom
- Payment Gateway
- Payment Processing
- Acquiring
- Card Payments
- Tokenization
- Subscription
- 3D Secure
- Point-of-Sale
- Webhook
- Payouts
---
