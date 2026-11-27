---
api_specs:
- filename: earningscalls-dev-companies-api-openapi.yml
  format: yaml
  label: earningscalls-dev Companies API
  slug: earningscalls-dev-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/earningscalls-dev/openapi/earningscalls-dev-companies-api-openapi.yml
- filename: earningscalls-dev-earnings-api-openapi.yml
  format: yaml
  label: earningscalls-dev Earnings API
  slug: earningscalls-dev-earnings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/earningscalls-dev/openapi/earningscalls-dev-earnings-api-openapi.yml
- filename: earningscalls-dev-exports-api-openapi.yml
  format: yaml
  label: earningscalls-dev Exports API
  slug: earningscalls-dev-exports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/earningscalls-dev/openapi/earningscalls-dev-exports-api-openapi.yml
- filename: earningscalls-dev-issuers-api-openapi.yml
  format: yaml
  label: earningscalls-dev Issuers API
  slug: earningscalls-dev-issuers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/earningscalls-dev/openapi/earningscalls-dev-issuers-api-openapi.yml
- filename: earningscalls-dev-metadata-api-openapi.yml
  format: yaml
  label: earningscalls-dev Metadata API
  slug: earningscalls-dev-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/earningscalls-dev/openapi/earningscalls-dev-metadata-api-openapi.yml
- filename: earningscalls-dev-search-api-openapi.yml
  format: yaml
  label: earningscalls-dev Search API
  slug: earningscalls-dev-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/earningscalls-dev/openapi/earningscalls-dev-search-api-openapi.yml
- filename: earningscalls-dev-speakers-api-openapi.yml
  format: yaml
  label: earningscalls-dev Speakers API
  slug: earningscalls-dev-speakers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/earningscalls-dev/openapi/earningscalls-dev-speakers-api-openapi.yml
- filename: earningscalls-dev-transcripts-api-openapi.yml
  format: yaml
  label: earningscalls-dev Transcripts API
  slug: earningscalls-dev-transcripts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/earningscalls-dev/openapi/earningscalls-dev-transcripts-api-openapi.yml
- filename: earningscalls-dev-webhooks-api-openapi.yml
  format: yaml
  label: earningscalls-dev Webhooks API
  slug: earningscalls-dev-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/earningscalls-dev/openapi/earningscalls-dev-webhooks-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Requests from external agents or systems may not be forwarded to the API, directly or in rewritten form;
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: inference against a third-party model inside Customer's own pipeline does not.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: https://earningscalls.dev/llms.txt
    x-probed: https://earningscalls.dev
  train_ai:
    stance: conditional
    text: Using the data as training material for a machine-learning model that is offered to third parties requires our prior written consent
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: earningscalls-dev
provenance_date: '2026-11-09'
provider_name: earningscalls-dev
provider_slug: earningscalls-dev
slug: earningscalls-dev-ai-preferences
source_date: '2026-11-09'
source_filename: earningscalls-dev-ai-preferences.yml
source_heading: AI Preferences
source_page: https://earningscalls.dev/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: earningscalls-dev\naid: earningscalls-dev\nurl: https://earningscalls.dev/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: Using the data as training material for a machine-learning model that is offered to third parties requires\n    our prior written consent\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: inference against a third-party model inside Customer's own pipeline does not.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Requests from external agents or systems may not be forwarded\
  \ to the API, directly or in rewritten form;\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://earningscalls.dev/llms.txt\n  x-probed: https://earningscalls.dev\n"
source_yaml_url: https://artifacts.apis.io/earningscalls-dev/ai-preferences/earningscalls-dev-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from earningscalls-dev's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Finance
- Data
- Transcripts
- Earnings Calls
---
