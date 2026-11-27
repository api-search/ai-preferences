---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: access the Service via any automated system or take any action that may impose an unreasonable load on the Services or the underlying infrastructure
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: any LLM processing may involve transfer of Customer Data outside the Customer’s IT-Infrastructure.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://deepjudge.ai
  train_ai:
    stance: conditional
    text: DeepJudge does not use Customer Data to train the artificial intelligence
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Deepjudge
provenance_date: '2026-11-09'
provider_name: Deepjudge
provider_slug: deepjudge
slug: deepjudge-ai-preferences
source_date: '2026-11-09'
source_filename: deepjudge-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.deepjudge.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Deepjudge\naid: deepjudge\nurl: https://www.deepjudge.ai/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: DeepJudge does not use Customer Data to train the artificial intelligence\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: any LLM processing may involve transfer of Customer Data outside the Customer’s IT-Infrastructure.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: access the Service via any automated system or take any action that may impose an unreasonable load on the\n    Services or\
  \ the underlying infrastructure\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://deepjudge.ai\n"
source_yaml_url: https://artifacts.apis.io/deepjudge/ai-preferences/deepjudge-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Deepjudge's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Legal Tech
- Legal AI
- Knowledge Management
- Enterprise Search
- AI Agents
- Document Intelligence
- MCP
---
