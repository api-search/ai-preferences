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
    llms_txt_url: https://www.straiker.ai/llms.txt
    x-probed: https://www.straiker.ai
  train_ai:
    stance: conditional
    text: Customer agrees that Straiker may use Customer Data to train and improve the Services, provided that such Customer Data is de-identified and does not identify Customer as the source of the Customer Data.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Straiker
provenance_date: '2026-11-10'
provider_name: Straiker
provider_slug: straiker
slug: straiker-ai-preferences
source_date: '2026-11-10'
source_filename: straiker-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.straiker.ai/legal/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Straiker\naid: straiker\nurl: https://www.straiker.ai/legal/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: Customer agrees that Straiker may use Customer Data to train and improve the Services, provided that such\n    Customer Data is de-identified and does not identify Customer as the source of the Customer Data.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n\
  \  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.straiker.ai/llms.txt\n  x-probed: https://www.straiker.ai\n"
source_yaml_url: https://artifacts.apis.io/straiker/ai-preferences/straiker-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from Straiker's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Security
- Artificial Intelligence
- AI Security
- AI Agents
- Runtime Security
- LLM Security
- MCP
---
