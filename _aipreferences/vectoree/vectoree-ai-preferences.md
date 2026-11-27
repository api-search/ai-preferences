---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: If you connect AI Agents or automated clients, you remain fully responsible for their actions, prompts, tool calls, and outputs under your account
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
    llms_txt_url: null
    x-probed: https://vectoree.ai
  train_ai:
    stance: prohibited
    text: We do not use Customer Data to train foundation models for other customers.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Vectoree
provenance_date: '2026-11-10'
provider_name: Vectoree
provider_slug: vectoree
slug: vectoree-ai-preferences
source_date: '2026-11-10'
source_filename: vectoree-ai-preferences.yml
source_heading: AI Preferences
source_page: https://vectoree.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Vectoree\naid: vectoree\nurl: https://vectoree.ai/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We do not use Customer Data to train foundation models for other customers.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: If you connect AI Agents or automated clients, you remain fully responsible for their actions, prompts,\n    tool calls, and outputs under your account\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header:\
  \ false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://vectoree.ai\n"
source_yaml_url: https://artifacts.apis.io/vectoree/ai-preferences/vectoree-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Vectoree's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Backend-as-a-Service
- OpenAI-Compatible
- Agents
---
