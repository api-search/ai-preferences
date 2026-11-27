---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Maisa may suspend Customer’s and End Users’ access to and use of the Services if Maisa becomes aware or has reasonable grounds to believe that Customer or End Users are using the Services against or in breach of the Acceptable Use Policy or this Agreement.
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
    llms_txt_url: https://maisa.ai/llms.txt
    x-probed: https://maisa.ai
  train_ai:
    stance: prohibited
    text: Maisa will only use Input to provide the Services to Customer and will not use it for any other purposes, including that Maisa will not use Input to train machine learning models, unless expressly permitted by Customer.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Maisa
provenance_date: '2026-11-10'
provider_name: Maisa
provider_slug: maisa
slug: maisa-ai-preferences
source_date: '2026-11-10'
source_filename: maisa-ai-preferences.yml
source_heading: AI Preferences
source_page: https://maisa.ai/legal/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Maisa\naid: maisa\nurl: https://maisa.ai/legal/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Maisa will only use Input to provide the Services to Customer and will not use it for any other purposes,\n    including that Maisa will not use Input to train machine learning models, unless expressly permitted by Customer.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Maisa may suspend Customer’s and End Users’ access to and use of\
  \ the Services if Maisa becomes aware or\n    has reasonable grounds to believe that Customer or End Users are using the Services against or in breach of\n    the Acceptable Use Policy or this Agreement.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://maisa.ai/llms.txt\n  x-probed: https://maisa.ai\n"
source_yaml_url: https://artifacts.apis.io/maisa/ai-preferences/maisa-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Maisa's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- AI Agents
- Digital Workers
- Business Process Automation
- Enterprise Automation
- Banking
- Insurance
---
