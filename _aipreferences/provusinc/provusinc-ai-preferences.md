---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You will not use any robot or any other automatic device and you will not use any manual process to monitor or to copy any information in the Website for any unauthorized purpose.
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
    llms_txt_url: https://provus.ai/llms.txt
    x-probed: https://provus.ai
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
name: Provus
provenance_date: '2026-11-10'
provider_name: Provus
provider_slug: provusinc
slug: provusinc-ai-preferences
source_date: '2026-11-10'
source_filename: provusinc-ai-preferences.yml
source_heading: AI Preferences
source_page: https://provus.ai/terms-of-service/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Provus\naid: provusinc\nurl: https://provus.ai/terms-of-service/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: You will not use any robot or any other automatic device and you will not use any manual process to monitor\n    or to copy any information in the Website for any unauthorized purpose.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals:\
  \ false\n  ai_txt_url: null\n  llms_txt_url: https://provus.ai/llms.txt\n  x-probed: https://provus.ai\n"
source_yaml_url: https://artifacts.apis.io/provusinc/ai-preferences/provusinc-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Provus's own page on 2026-11-10.
synthetic: false
tags:
- Company
- CPQ
- Services Quoting
- Professional Services
- Pricing
- AI Agents
- Sales
- Software-as-a-Service
---
