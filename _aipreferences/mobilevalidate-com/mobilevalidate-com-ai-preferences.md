---
api_specs:
- filename: mobilevalidate-com-account-api-openapi.yml
  format: yaml
  label: mobilevalidate-com Account API
  slug: mobilevalidate-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mobilevalidate-com/openapi/mobilevalidate-com-account-api-openapi.yml
- filename: mobilevalidate-com-catalog-api-openapi.yml
  format: yaml
  label: mobilevalidate-com Catalog API
  slug: mobilevalidate-com-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mobilevalidate-com/openapi/mobilevalidate-com-catalog-api-openapi.yml
- filename: mobilevalidate-com-jobs-api-openapi.yml
  format: yaml
  label: mobilevalidate-com Jobs API
  slug: mobilevalidate-com-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mobilevalidate-com/openapi/mobilevalidate-com-jobs-api-openapi.yml
- filename: mobilevalidate-com-keys-api-openapi.yml
  format: yaml
  label: mobilevalidate-com Keys API
  slug: mobilevalidate-com-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mobilevalidate-com/openapi/mobilevalidate-com-keys-api-openapi.yml
- filename: mobilevalidate-com-lookup-api-openapi.yml
  format: yaml
  label: mobilevalidate-com Lookup API
  slug: mobilevalidate-com-lookup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mobilevalidate-com/openapi/mobilevalidate-com-lookup-api-openapi.yml
- filename: mobilevalidate-com-system-api-openapi.yml
  format: yaml
  label: mobilevalidate-com System API
  slug: mobilevalidate-com-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mobilevalidate-com/openapi/mobilevalidate-com-system-api-openapi.yml
- filename: mobilevalidate-com-webhooks-api-openapi.yml
  format: yaml
  label: mobilevalidate-com Webhooks API
  slug: mobilevalidate-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mobilevalidate-com/openapi/mobilevalidate-com-webhooks-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: conditional
    text: You are responsible for every act and omission of anyone using your account or keys, including employees, contractors, customers of yours and AI agents, as if they were your own.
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
    llms_txt_url: https://mobilevalidate.com/llms.txt
    x-probed: https://mobilevalidate.com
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
name: mobilevalidate-com
provenance_date: '2026-11-10'
provider_name: mobilevalidate-com
provider_slug: mobilevalidate-com
slug: mobilevalidate-com-ai-preferences
source_date: '2026-11-10'
source_filename: mobilevalidate-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://mobilevalidate.com/legal/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: mobilevalidate-com\naid: mobilevalidate-com\nurl: https://mobilevalidate.com/legal/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: You are responsible for every act and omission of anyone using your account or keys, including employees,\n    contractors, customers of yours and AI agents, as if they were your own.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header:\
  \ false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://mobilevalidate.com/llms.txt\n  x-probed: https://mobilevalidate.com\n"
source_yaml_url: https://artifacts.apis.io/mobilevalidate-com/ai-preferences/mobilevalidate-com-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from mobilevalidate-com's own page on 2026-11-10.
synthetic: false
tags:
- Fraud Prevention
- Phone Validation
- Email Verification
- API Service
- Telecommunications
---
