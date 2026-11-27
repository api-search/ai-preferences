---
api_specs:
- filename: dibri-ai-openapi-generated.yml
  format: yaml
  label: Dibri API
  slug: dibri-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dibri-ai/openapi/_ae-authored/dibri-ai-openapi-generated.yml
claim_count: 3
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
    text: including sending passages to our AI model provider, only as needed to provide the Service to you.
  signals:
    ai_txt_url: null
    aipref_header: null
    content_signals: null
    llms_txt_url: null
    x-probed: https://dibri.ai
  train_ai:
    stance: prohibited
    text: We don't use Your Content to train AI models.
  train_genai:
    stance: prohibited
    text: We don't use Your Content to train AI models.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Dibri
provenance_date: '2026-11-09'
provider_name: Dibri
provider_slug: dibri-ai
slug: dibri-ai-ai-preferences
source_date: '2026-11-09'
source_filename: dibri-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://dibri.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Dibri\naid: dibri-ai\nurl: https://dibri.ai/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We don't use Your Content to train AI models.\ntrain_genai:\n  stance: prohibited\n  text: We don't use Your Content to train AI models.\nai_use:\n  stance: conditional\n  text: including sending passages to our AI model provider, only as needed to provide the Service to you.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: null\n  content_signals: null\n  ai_txt_url:\
  \ null\n  llms_txt_url: null\n  x-probed: https://dibri.ai\n"
source_yaml_url: https://artifacts.apis.io/dibri-ai/ai-preferences/dibri-ai-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
summary_line: 3 quoted statements, read from Dibri's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- AI Agents
- Knowledge Base
- RAG
- Customer Service
- MCP
- REST API
---
