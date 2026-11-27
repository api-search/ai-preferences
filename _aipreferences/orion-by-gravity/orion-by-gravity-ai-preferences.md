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
    stance: conditional
    text: Provider shall process Customer Data strictly in accordance with this Agreement for the purpose of providing the Services.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: https://www.bygravity.com/llms.txt
    x-probed: https://www.bygravity.com
  train_ai:
    stance: prohibited
    text: Provider shall not, under any circumstances, use Customer Data (including any data of the Customer's end clients, or derived data, insights, or patterns extracted from Customer Data) as Training Data.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Orion by Gravity
provenance_date: '2026-11-10'
provider_name: Orion by Gravity
provider_slug: orion-by-gravity
slug: orion-by-gravity-ai-preferences
source_date: '2026-11-10'
source_filename: orion-by-gravity-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.bygravity.com/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Orion by Gravity\naid: orion-by-gravity\nurl: https://www.bygravity.com/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Provider shall not, under any circumstances, use Customer Data (including any data of the Customer's end\n    clients, or derived data, insights, or patterns extracted from Customer Data) as Training Data.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: Provider shall process Customer Data strictly in accordance with this Agreement for the purpose of providing\n    the Services.\nagent_onboarding:\n  stance: unstated\n\
  \  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://www.bygravity.com/llms.txt\n  x-probed: https://www.bygravity.com\n"
source_yaml_url: https://artifacts.apis.io/orion-by-gravity/ai-preferences/orion-by-gravity-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
summary_line: 2 quoted statements, read from Orion by Gravity's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Analytics
- Business Intelligence
- Artificial Intelligence
- Data
- MCP
- Data Warehouse
- Software-as-a-Service
---
