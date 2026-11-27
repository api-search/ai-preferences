---
api_specs:
- filename: jodo-webhooks-asyncapi.yml
  format: yaml
  label: Jodo Webhooks
  slug: jodo-webhooks
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/jodo/asyncapi/jodo-webhooks-asyncapi.yml
- filename: jodo-configuration-api-openapi.yml
  format: yaml
  label: Jodo Configuration API
  slug: jodo-configuration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jodo/openapi/jodo-configuration-api-openapi.yml
- filename: jodo-flex-api-openapi.yml
  format: yaml
  label: Jodo Flex API
  slug: jodo-flex-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jodo/openapi/jodo-flex-api-openapi.yml
- filename: jodo-pay-api-openapi.yml
  format: yaml
  label: Jodo Pay API
  slug: jodo-pay-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jodo/openapi/jodo-pay-api-openapi.yml
- filename: jodo-students-api-openapi.yml
  format: yaml
  label: Jodo Students API
  slug: jodo-students-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jodo/openapi/jodo-students-api-openapi.yml
- filename: jodo-users-api-openapi.yml
  format: yaml
  label: Jodo Users API
  slug: jodo-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jodo/openapi/jodo-users-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You shall not use any "deep-link", "page-scrape", "robot", "spider" or other automatic device, program, algorithm or methodology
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
    llms_txt_url: null
    x-probed: https://www.jodo.in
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
name: Jodo
provenance_date: '2026-11-09'
provider_name: Jodo
provider_slug: jodo
slug: jodo-ai-preferences
source_date: '2026-11-09'
source_filename: jodo-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.jodo.in/terms-and-conditions/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Jodo\naid: jodo\nurl: https://www.jodo.in/terms-and-conditions/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: You shall not use any \"deep-link\", \"page-scrape\", \"robot\", \"spider\" or other automatic device, program,\n    algorithm or methodology\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url:\
  \ null\n  x-probed: https://www.jodo.in\n"
source_yaml_url: https://artifacts.apis.io/jodo/ai-preferences/jodo-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Jodo's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Payments
- Education
- Fintech
- Fee Collection
- Lending
- India
- Webhook
- ERP Integration
- Financial Services
---
