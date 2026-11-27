---
api_specs:
- filename: intely-apps-api-openapi.yml
  format: yaml
  label: Intely Apps API
  slug: intely-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/intely/openapi/intely-apps-api-openapi.yml
- filename: intely-connect-api-openapi.yml
  format: yaml
  label: Intely Connect API
  slug: intely-connect-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/intely/openapi/intely-connect-api-openapi.yml
- filename: intely-data-processor-api-openapi.yml
  format: yaml
  label: Intely Data Processor API
  slug: intely-data-processor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/intely/openapi/intely-data-processor-api-openapi.yml
- filename: intely-forms-api-openapi.yml
  format: yaml
  label: Intely Forms API
  slug: intely-forms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/intely/openapi/intely-forms-api-openapi.yml
- filename: intely-identity-management-api-openapi.yml
  format: yaml
  label: Intely Identity Management API
  slug: intely-identity-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/intely/openapi/intely-identity-management-api-openapi.yml
- filename: intely-rosetta-api-openapi.yml
  format: yaml
  label: Intely Rosetta API
  slug: intely-rosetta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/intely/openapi/intely-rosetta-api-openapi.yml
- filename: intely-storage-api-openapi.yml
  format: yaml
  label: Intely Storage API
  slug: intely-storage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/intely/openapi/intely-storage-api-openapi.yml
- filename: intely-webhooks-api-openapi.yml
  format: yaml
  label: Intely Webhooks API
  slug: intely-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/intely/openapi/intely-webhooks-api-openapi.yml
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
    llms_txt_url: https://www.intely.io/llms.txt
    x-probed: https://intely.io
  train_ai:
    stance: allowed
    text: for benchmarking, AI training, and other purposes related to the Services or its business; provided that such data is used and shared with others only in aggregate and de-identified form.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Intely
provenance_date: '2026-11-09'
provider_name: Intely
provider_slug: intely
slug: intely-ai-preferences
source_date: '2026-11-09'
source_filename: intely-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.intely.io/terms-conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Intely\naid: intely\nurl: https://www.intely.io/terms-conditions\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: allowed\n  text: for benchmarking, AI training, and other purposes related to the Services or its business; provided that\n    such data is used and shared with others only in aggregate and de-identified form.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals:\
  \ false\n  ai_txt_url: null\n  llms_txt_url: https://www.intely.io/llms.txt\n  x-probed: https://intely.io\n"
source_yaml_url: https://artifacts.apis.io/intely/ai-preferences/intely-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from Intely's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Low-Code
- Automation
- API Platform
- Enterprise
---
