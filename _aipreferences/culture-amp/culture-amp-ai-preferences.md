---
api_specs:
- filename: culture-amp-employees-api-openapi.yml
  format: yaml
  label: Culture Amp Employees API
  slug: culture-amp-employees-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/culture-amp/openapi/culture-amp-employees-api-openapi.yml
- filename: culture-amp-performance-api-openapi.yml
  format: yaml
  label: Culture Amp Performance API
  slug: culture-amp-performance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/culture-amp/openapi/culture-amp-performance-api-openapi.yml
- filename: culture-amp-surveys-api-openapi.yml
  format: yaml
  label: Culture Amp Surveys API
  slug: culture-amp-surveys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/culture-amp/openapi/culture-amp-surveys-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: where the third party service is capable of retrieving Customer Data from, or initiating actions within, the Services, any instruction, request or action submitted through that third party service will be deemed to have been authorized by the Customer or the relevant user.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: If the Customer chooses to connect, enable or use any third party service with the Services (including any API integration, AI system, AI agent, autonomous workflow or similar third party integration), the Customer is solely responsible for that third party service and its use.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.cultureamp.com/llms.txt
    x-probed: https://www.cultureamp.com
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
name: Culture Amp
provenance_date: '2026-11-09'
provider_name: Culture Amp
provider_slug: culture-amp
slug: culture-amp-ai-preferences
source_date: '2026-11-09'
source_filename: culture-amp-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.cultureamp.com/company/legal/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Culture Amp\naid: culture-amp\nurl: https://www.cultureamp.com/company/legal/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: If the Customer chooses to connect, enable or use any third party service with the Services (including any\n    API integration, AI system, AI agent, autonomous workflow or similar third party integration), the Customer\n    is solely responsible for that third party service and its use.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance:\
  \ conditional\n  text: where the third party service is capable of retrieving Customer Data from, or initiating actions within,\n    the Services, any instruction, request or action submitted through that third party service will be deemed to\n    have been authorized by the Customer or the relevant user.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.cultureamp.com/llms.txt\n  x-probed: https://www.cultureamp.com\n"
source_yaml_url: https://artifacts.apis.io/culture-amp/ai-preferences/culture-amp-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from Culture Amp's own page on 2026-11-09.
synthetic: false
tags:
- Human Resources
- Employee Engagement
- Performance Management
- People Analytics
- Surveys
- Australia
---
