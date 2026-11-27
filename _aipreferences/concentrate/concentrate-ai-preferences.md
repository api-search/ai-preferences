---
api_specs:
- filename: concentrate-decisions-api-openapi.yml
  format: yaml
  label: Concentrate Decisions API
  slug: concentrate-decisions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/concentrate/openapi/concentrate-decisions-api-openapi.yml
- filename: concentrate-messages-api-openapi.yml
  format: yaml
  label: Concentrate Messages API
  slug: concentrate-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/concentrate/openapi/concentrate-messages-api-openapi.yml
- filename: concentrate-models-api-openapi.yml
  format: yaml
  label: Concentrate Models API
  slug: concentrate-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/concentrate/openapi/concentrate-models-api-openapi.yml
- filename: concentrate-responses-api-openapi.yml
  format: yaml
  label: Concentrate Responses API
  slug: concentrate-responses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/concentrate/openapi/concentrate-responses-api-openapi.yml
- filename: concentrate-systemone-api-openapi.yml
  format: yaml
  label: Concentrate Systemone API
  slug: concentrate-systemone-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/concentrate/openapi/concentrate-systemone-api-openapi.yml
- filename: concentrate-chat-completions-api-openapi.yml
  format: yaml
  label: Concentrate Chat Completions API
  slug: concentrate-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/concentrate/openapi/concentrate-chat-completions-api-openapi.yml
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
    llms_txt_url: https://concentrate.ai/llms.txt
    x-probed: https://concentrate.ai
  train_ai:
    stance: conditional
    text: To the extent Customer you have enabled Auto-Router, you authorize Concentrate to use your Customer Data to train, develop, and improve the Auto-Router’s overall performance for you.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Concentrate
provenance_date: '2026-11-09'
provider_name: Concentrate
provider_slug: concentrate
slug: concentrate-ai-preferences
source_date: '2026-11-09'
source_filename: concentrate-ai-preferences.yml
source_heading: AI Preferences
source_page: https://concentrate.ai/legal/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Concentrate\naid: concentrate\nurl: https://concentrate.ai/legal/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: To the extent Customer you have enabled Auto-Router, you authorize Concentrate to use your Customer Data\n    to train, develop, and improve the Auto-Router’s overall performance for you.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header:\
  \ false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://concentrate.ai/llms.txt\n  x-probed: https://concentrate.ai\n"
source_yaml_url: https://artifacts.apis.io/concentrate/ai-preferences/concentrate-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from Concentrate's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- LLM
- Gateways
- Platform
---
