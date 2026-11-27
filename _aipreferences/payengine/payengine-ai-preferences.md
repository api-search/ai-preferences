---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You may not use any robot, spider, or other automatic device or manual process to monitor or copy the Site or its content without our prior written permission.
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
    x-probed: https://www.payengine.co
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
name: PayEngine
provenance_date: '2026-11-10'
provider_name: PayEngine
provider_slug: payengine
slug: payengine-ai-preferences
source_date: '2026-11-10'
source_filename: payengine-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.payengine.co/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: PayEngine\naid: payengine\nurl: https://www.payengine.co/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: You may not use any robot, spider, or other automatic device or manual process to monitor or copy the Site\n    or its content without our prior written permission.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n\
  \  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.payengine.co\n"
source_yaml_url: https://artifacts.apis.io/payengine/ai-preferences/payengine-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from PayEngine's own page on 2026-11-10.
synthetic: false
tags:
- Payments
- Embedded Payments
- Payment Facilitation
- Merchant Onboarding
- Payment Gateway
- Financial Services
- ACH
- Tokenization
- Webhook
- Fintech
- Company
---
