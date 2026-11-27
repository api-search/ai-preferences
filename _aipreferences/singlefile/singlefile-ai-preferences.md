---
api_specs:
- filename: singlefile-documents-api-openapi.yml
  format: yaml
  label: SingleFile Documents API
  slug: singlefile-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/singlefile/openapi/singlefile-documents-api-openapi.yml
- filename: singlefile-entities-api-openapi.yml
  format: yaml
  label: SingleFile Entities API
  slug: singlefile-entities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/singlefile/openapi/singlefile-entities-api-openapi.yml
- filename: singlefile-jurisdictions-api-openapi.yml
  format: yaml
  label: SingleFile Jurisdictions API
  slug: singlefile-jurisdictions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/singlefile/openapi/singlefile-jurisdictions-api-openapi.yml
- filename: singlefile-orders-api-openapi.yml
  format: yaml
  label: SingleFile Orders API
  slug: singlefile-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/singlefile/openapi/singlefile-orders-api-openapi.yml
- filename: singlefile-organizations-api-openapi.yml
  format: yaml
  label: SingleFile Organizations API
  slug: singlefile-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/singlefile/openapi/singlefile-organizations-api-openapi.yml
- filename: singlefile-schemas-api-openapi.yml
  format: yaml
  label: SingleFile Schemas API
  slug: singlefile-schemas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/singlefile/openapi/singlefile-schemas-api-openapi.yml
- filename: singlefile-tasks-api-openapi.yml
  format: yaml
  label: SingleFile Tasks API
  slug: singlefile-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/singlefile/openapi/singlefile-tasks-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Access the Services or services provided by a Third-Party Provider through unauthorized means (for instance, scraping or crawling);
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
    llms_txt_url: https://www.singlefile.ai/llms.txt
    x-probed: https://www.singlefile.ai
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
name: SingleFile
provenance_date: '2026-11-10'
provider_name: SingleFile
provider_slug: singlefile
slug: singlefile-ai-preferences
source_date: '2026-11-10'
source_filename: singlefile-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.singlefile.ai/terms-of-service/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: SingleFile\naid: singlefile\nurl: https://www.singlefile.ai/terms-of-service/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Access the Services or services provided by a Third-Party Provider through unauthorized means (for instance,\n    scraping or crawling);\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url:\
  \ null\n  llms_txt_url: https://www.singlefile.ai/llms.txt\n  x-probed: https://www.singlefile.ai\n"
source_yaml_url: https://artifacts.apis.io/singlefile/ai-preferences/singlefile-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from SingleFile's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Compliance
- Legal
- Entity Management
- Corporate Compliance
- Registered Agent
- Business Filings
- Regulatory
- Webhook
- OAuth
- Authentication
---
