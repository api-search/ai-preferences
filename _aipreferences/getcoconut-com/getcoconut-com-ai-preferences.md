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
    llms_txt_url: https://www.getcoconut.com/llms.txt
    x-probed: https://www.getcoconut.com
  train_ai:
    stance: allowed
    text: Conversations with the chatbot may be logged and reviewed for quality, training, and compliance purposes.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Coconut
provenance_date: '2026-11-09'
provider_name: Coconut
provider_slug: getcoconut-com
slug: getcoconut-com-ai-preferences
source_date: '2026-11-09'
source_filename: getcoconut-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.getcoconut.com/legal/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Coconut\naid: getcoconut-com\nurl: https://www.getcoconut.com/legal/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: allowed\n  text: Conversations with the chatbot may be logged and reviewed for quality, training, and compliance purposes.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.getcoconut.com/llms.txt\n\
  \  x-probed: https://www.getcoconut.com\n"
source_yaml_url: https://artifacts.apis.io/getcoconut-com/ai-preferences/getcoconut-com-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from Coconut's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Fintech
- Accounting
- Software-as-a-Service
---
