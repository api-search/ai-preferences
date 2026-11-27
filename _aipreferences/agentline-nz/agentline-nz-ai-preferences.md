---
api_specs:
- filename: agentline-nz-api-openapi.json
  format: json
  label: Agentline API API
  slug: agentline-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentline-nz/openapi/_original/agentline-nz-api-openapi.json
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Free and trial accounts can only send messages to their owner's verified email address.
  agent_onboarding:
    stance: conditional
    text: Until its owner opens the verification link we email them, which confirms the agent's API key, an account created by an AI agent can send only to the owner's verified email address, at most 5 messages a day.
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
    llms_txt_url: https://agentline.nz/llms.txt
    x-probed: https://agentline.nz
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
name: Agentline NZ
provenance_date: '2026-11-09'
provider_name: Agentline NZ
provider_slug: agentline-nz
slug: agentline-nz-ai-preferences
source_date: '2026-11-09'
source_filename: agentline-nz-ai-preferences.yml
source_heading: AI Preferences
source_page: https://agentline.nz/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Agentline NZ\naid: agentline-nz\nurl: https://agentline.nz/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: conditional\n  text: Until its owner opens the verification link we email them, which confirms the agent's API key, an account\n    created by an AI agent can send only to the owner's verified email address, at most 5 messages a day.\nagent_actions:\n  stance: conditional\n  text: Free and trial accounts can only send messages to their owner's verified\
  \ email address.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://agentline.nz/llms.txt\n  x-probed: https://agentline.nz\n"
source_yaml_url: https://artifacts.apis.io/agentline-nz/ai-preferences/agentline-nz-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
summary_line: 2 quoted statements, read from Agentline NZ's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Email
- Assistant
- NZ
- Software-as-a-Service
- Company
---
