---
api_specs:
- filename: flexpa-openapi.yml
  format: yaml
  label: Flexpa API
  slug: flexpa-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flexpa/openapi/flexpa-openapi.yml
- filename: flexpa-access-tokens-api-openapi.yml
  format: yaml
  label: Flexpa Access Tokens API
  slug: flexpa-access-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flexpa/openapi/flexpa-access-tokens-api-openapi.yml
- filename: flexpa-claims-data-api-openapi.yml
  format: yaml
  label: Flexpa Claims Data API
  slug: flexpa-claims-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flexpa/openapi/flexpa-claims-data-api-openapi.yml
- filename: flexpa-fhir-api-openapi.yml
  format: yaml
  label: Flexpa FHIR API
  slug: flexpa-fhir-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flexpa/openapi/flexpa-fhir-api-openapi.yml
- filename: flexpa-link-api-openapi.yml
  format: yaml
  label: Flexpa Consent Authorization API
  slug: flexpa-link-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flexpa/openapi/flexpa-link-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: '(c) interfere with the integrity or performance of the Flexpa Platform, Services, or their data by: (1) attempting unauthorized access to the Services or its systems'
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
    llms_txt_url: https://www.flexpa.com/llms.txt
    x-probed: https://www.flexpa.com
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
name: Flexpa
provenance_date: '2026-11-09'
provider_name: Flexpa
provider_slug: flexpa
slug: flexpa-ai-preferences
source_date: '2026-11-09'
source_filename: flexpa-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.flexpa.com/docs/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Flexpa\naid: flexpa\nurl: https://www.flexpa.com/docs/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: '(c) interfere with the integrity or performance of the Flexpa Platform, Services, or their data by: (1)\n    attempting unauthorized access to the Services or its systems'\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url:\
  \ null\n  llms_txt_url: https://www.flexpa.com/llms.txt\n  x-probed: https://www.flexpa.com\n"
source_yaml_url: https://artifacts.apis.io/flexpa/ai-preferences/flexpa-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Flexpa's own page on 2026-11-09.
synthetic: false
tags:
- Healthcare
- FHIR
- Patient Access
- Claims Data
- Health Insurance
---
