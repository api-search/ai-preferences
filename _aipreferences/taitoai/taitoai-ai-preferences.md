---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: we may set and enforce reasonable usage limits across any access method, including our web interface, public API, Model Context Protocol (MCP) server, and in-product AI agent.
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
    content_signals: true
    llms_txt_url: https://taito.ai/llms.txt
    x-probed: https://taito.ai
  train_ai:
    stance: prohibited
    text: We do not use your data — including the personal data you process through the service — to train, fine-tune, or otherwise develop any generative AI or machine learning model, whether ours or a third party’s.
  train_genai:
    stance: prohibited
    text: We do not use your data — including the personal data you process through the service — to train, fine-tune, or otherwise develop any generative AI or machine learning model, whether ours or a third party’s.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Taito.ai
provenance_date: '2026-11-10'
provider_name: Taito.ai
provider_slug: taitoai
slug: taitoai-ai-preferences
source_date: '2026-11-10'
source_filename: taitoai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://taito.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Taito.ai\naid: taitoai\nurl: https://taito.ai/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We do not use your data — including the personal data you process through the service — to train, fine-tune,\n    or otherwise develop any generative AI or machine learning model, whether ours or a third party’s.\ntrain_genai:\n  stance: prohibited\n  text: We do not use your data — including the personal data you process through the service — to train, fine-tune,\n    or otherwise develop any generative AI or machine learning model, whether ours or a third party’s.\nai_use:\n  stance: unstated\n\
  \  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: we may set and enforce reasonable usage limits across any access method, including our web interface, public\n    API, Model Context Protocol (MCP) server, and in-product AI agent.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://taito.ai/llms.txt\n  x-probed: https://taito.ai\n"
source_yaml_url: https://artifacts.apis.io/taitoai/ai-preferences/taitoai-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_actions
summary_line: 3 quoted statements, read from Taito.ai's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Human Resources
- People Operations
- HRIS
- Performance Management
- Employee Experience
- AI Agents
- MCP
- Software-as-a-Service
- GDPR
- ISO 27001
---
