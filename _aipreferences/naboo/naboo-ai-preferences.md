---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: interfere with or disrupt the operation of the Services, or the servers or networks that host them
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
    llms_txt_url: https://www.uvi.io/llms.txt
    x-probed: https://www.naboo.ai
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
name: Naboo
provenance_date: '2026-11-10'
provider_name: Naboo
provider_slug: naboo
slug: naboo-ai-preferences
source_date: '2026-11-10'
source_filename: naboo-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.naboo.ai/terms-of-use.pdf
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Naboo\naid: naboo\nurl: https://www.naboo.ai/terms-of-use.pdf\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: interfere with or disrupt the operation of the Services, or the servers or networks that host them\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.uvi.io/llms.txt\n  x-probed:\
  \ https://www.naboo.ai\n"
source_yaml_url: https://artifacts.apis.io/naboo/ai-preferences/naboo-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Naboo's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- AI Agents
- Knowledge Graph
- Reasoning Layer
- GraphQL
- MCP
- Enterprise Software
- Developer Infrastructure
- RAG
---
