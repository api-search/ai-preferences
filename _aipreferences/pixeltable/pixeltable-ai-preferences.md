---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: software or AI agents acting with your credentials
  agent_onboarding:
    stance: allowed
    text: pxt new , or an AI agent acting for you, can create a free trial organization with no account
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
    llms_txt_url: https://www.pixeltable.com/llms.txt
    x-probed: https://www.pixeltable.com
  train_ai:
    stance: conditional
    text: Pixeltable does not use Customer Content to train machine-learning models and does not grant our subprocessors the right to, unless you opt in through a separate written agreement.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Pixeltable
provenance_date: '2026-11-10'
provider_name: Pixeltable
provider_slug: pixeltable
slug: pixeltable-ai-preferences
source_date: '2026-11-10'
source_filename: pixeltable-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.pixeltable.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Pixeltable\naid: pixeltable\nurl: https://www.pixeltable.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: Pixeltable does not use Customer Content to train machine-learning models and does not grant our subprocessors\n    the right to, unless you opt in through a separate written agreement.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: allowed\n  text: pxt new , or an AI agent acting for you, can create a free trial organization with no account\nagent_actions:\n  stance: conditional\n  text: software or\
  \ AI agents acting with your credentials\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://www.pixeltable.com/llms.txt\n  x-probed: https://www.pixeltable.com\n"
source_yaml_url: https://artifacts.apis.io/pixeltable/ai-preferences/pixeltable-ai-preferences.yml
stated_fields:
- train_ai
- agent_onboarding
- agent_actions
summary_line: 3 quoted statements, read from Pixeltable's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Ai Data
- Multimodal AI
- AI Data Infrastructure
- Vector Search
- Embeddings
- RAG
- Agent Memory
- MCP
- Open Source
- Python
- Data Orchestration
- Computed Columns
- Video Processing
- Machine Learning
- A2A
---
