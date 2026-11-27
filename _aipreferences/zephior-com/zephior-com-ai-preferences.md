---
claim_count: 2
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
    llms_txt_url: https://zephior.com/llms.txt
    x-probed: https://zephior.com
  train_ai:
    stance: prohibited
    text: Zephior does not use client content to train general-purpose models for itself or third parties.
  train_genai:
    stance: prohibited
    text: Zephior does not use client content to train general-purpose models for itself or third parties.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: zephior-com
provenance_date: '2026-11-10'
provider_name: zephior-com
provider_slug: zephior-com
slug: zephior-com-ai-preferences
source_date: '2026-11-10'
source_filename: zephior-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://zephior.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: zephior-com\naid: zephior-com\nurl: https://zephior.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Zephior does not use client content to train general-purpose models for itself or third parties.\ntrain_genai:\n  stance: prohibited\n  text: Zephior does not use client content to train general-purpose models for itself or third parties.\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals:\
  \ false\n  ai_txt_url: null\n  llms_txt_url: https://zephior.com/llms.txt\n  x-probed: https://zephior.com\n"
source_yaml_url: https://artifacts.apis.io/zephior-com/ai-preferences/zephior-com-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
summary_line: 2 quoted statements, read from zephior-com's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Procurement
- Tender
- Marketplace
---
