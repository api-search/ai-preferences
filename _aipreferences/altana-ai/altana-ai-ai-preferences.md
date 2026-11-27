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
    llms_txt_url: https://altana.ai/llms.txt
    x-probed: https://altana.ai
  train_ai:
    stance: conditional
    text: Altana will not use any Customer Data that Altana processes in connection with the Services to train without Customer’s consent
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Altana AI
provenance_date: '2026-11-09'
provider_name: Altana AI
provider_slug: altana-ai
slug: altana-ai-ai-preferences
source_date: '2026-11-09'
source_filename: altana-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://altana.ai/legal
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Altana AI\naid: altana-ai\nurl: https://altana.ai/legal\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: conditional\n  text: Altana will not use any Customer Data that Altana processes in connection with the Services to train without\n    Customer’s consent\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url:\
  \ https://altana.ai/llms.txt\n  x-probed: https://altana.ai\n"
source_yaml_url: https://artifacts.apis.io/altana-ai/ai-preferences/altana-ai-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from Altana AI's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Supply Chain
- Trade Compliance
- Supply Chain Intelligence
- Knowledge Graph
- Risk Management
- Government
- Sourcing And Procurement
- Value Chain
---
