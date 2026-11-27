---
api_specs:
- filename: capxule-ai-account-api-openapi.yml
  format: yaml
  label: Capxule Account API
  slug: capxule-ai-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/capxule-ai/openapi/capxule-ai-account-api-openapi.yml
- filename: capxule-ai-catalog-api-openapi.yml
  format: yaml
  label: Capxule Catalog API
  slug: capxule-ai-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/capxule-ai/openapi/capxule-ai-catalog-api-openapi.yml
- filename: capxule-ai-plan-api-openapi.yml
  format: yaml
  label: Capxule Plan API
  slug: capxule-ai-plan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/capxule-ai/openapi/capxule-ai-plan-api-openapi.yml
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: walk a journey without a human
  agent_onboarding:
    stance: conditional
    text: open or connect a Capxule account for you under the email or phone number you named
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: ai-input=yes
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://capxule.com/llms.txt
    x-probed: https://capxule.com
  train_ai:
    stance: prohibited
    text: 'ai_train: no for every kind.'
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Capxule
provenance_date: '2026-11-09'
provider_name: Capxule
provider_slug: capxule-ai
slug: capxule-ai-ai-preferences
source_date: '2026-11-09'
source_filename: capxule-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://capxule.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Capxule\naid: capxule-ai\nurl: https://capxule.ai/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  sources:\n  - https://capxule.ai/terms\n  - https://capxule.com/terms\ntrain_ai:\n  stance: prohibited\n  text: 'ai_train: no for every kind.'\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: ai-input=yes\nagent_onboarding:\n  stance: conditional\n  text: open or connect a Capxule account for you under the email or phone number you named\nagent_actions:\n  stance: prohibited\n  text: walk a journey without a human\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header:\
  \ false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://capxule.com/llms.txt\n  x-probed: https://capxule.com\n"
source_yaml_url: https://artifacts.apis.io/capxule-ai/ai-preferences/capxule-ai-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_onboarding
- agent_actions
summary_line: 4 quoted statements, read from Capxule's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Context Marketplace
- Artificial Intelligence
- AI Agents
- MCP
- Education
- Test Preparation
- Knowledge
---
