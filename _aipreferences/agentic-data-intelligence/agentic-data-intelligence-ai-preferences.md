---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: access the Services via any automated system or take any action that may impose an unreasonable load on the Company's infrastructure, unless otherwise agreed by the Company
  agent_onboarding:
    stance: prohibited
    text: Accounts registered by bots or automated methods are not authorized and will be terminated.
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
    llms_txt_url: https://agentic-data.com/llms.txt
    x-probed: https://agentic-data.com
  train_ai:
    stance: conditional
    text: in anonymized and aggregated form for any purposes, including for external purposes.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Agentic Data Intelligence
provenance_date: '2026-11-09'
provider_name: Agentic Data Intelligence
provider_slug: agentic-data-intelligence
slug: agentic-data-intelligence-ai-preferences
source_date: '2026-11-09'
source_filename: agentic-data-intelligence-ai-preferences.yml
source_heading: AI Preferences
source_page: https://agentic-data.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Agentic Data Intelligence\naid: agentic-data-intelligence\nurl: https://agentic-data.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: in anonymized and aggregated form for any purposes, including for external purposes.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: Accounts registered by bots or automated methods are not authorized and will be terminated.\nagent_actions:\n  stance: prohibited\n  text: access the Services via any automated system or take any action that may impose an\
  \ unreasonable load on\n    the Company's infrastructure, unless otherwise agreed by the Company\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://agentic-data.com/llms.txt\n  x-probed: https://agentic-data.com\n"
source_yaml_url: https://artifacts.apis.io/agentic-data-intelligence/ai-preferences/agentic-data-intelligence-ai-preferences.yml
stated_fields:
- train_ai
- agent_onboarding
- agent_actions
summary_line: 3 quoted statements, read from Agentic Data Intelligence's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Data Analytics
- Agents
- MCP
- Agent Skills
- Semantics
- Data Governance
- Semantic Layer
- Data Intelligence
---
