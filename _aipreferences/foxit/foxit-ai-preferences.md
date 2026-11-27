---
api_specs:
- filename: foxit-document-generation-api-openapi.yml
  format: yaml
  label: Foxit eSign Document Generation API
  slug: foxit-document-generation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/foxit/openapi/foxit-document-generation-api-openapi.yml
- filename: foxit-documents-api-openapi.yml
  format: yaml
  label: Foxit eSign Documents API
  slug: foxit-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/foxit/openapi/foxit-documents-api-openapi.yml
- filename: foxit-foxit-esign-api-api-openapi.yml
  format: yaml
  label: Foxit eSign Foxit ESign API
  slug: foxit-foxit-esign-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/foxit/openapi/foxit-foxit-esign-api-api-openapi.yml
- filename: foxit-pdf-services-api-openapi.yml
  format: yaml
  label: Foxit eSign Pdf Services API
  slug: foxit-pdf-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/foxit/openapi/foxit-pdf-services-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use any data mining or similar data gathering and extraction methods in connection with the Products and/or Services;
  agent_onboarding:
    stance: conditional
    text: (k)create accounts for the purpose of violating the Agreement, including, but not limited to, creating fake accounts or for circumventing account termination;
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: Subject to your compliance with the Agreement, the AI service terms and conditions, and all the applicable laws, you own all its rights, title, and interest in and to Output.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.foxit.com/llms.txt
    x-probed: https://foxit.com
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
name: Foxit eSign
provenance_date: '2026-11-09'
provider_name: Foxit eSign
provider_slug: foxit
slug: foxit-ai-preferences
source_date: '2026-11-09'
source_filename: foxit-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.foxit.com/product/terms-of-service/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Foxit eSign\naid: foxit\nurl: https://www.foxit.com/product/terms-of-service/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: Subject to your compliance with the Agreement, the AI service terms and conditions, and all the applicable\n    laws, you own all its rights, title, and interest in and to Output.\nagent_onboarding:\n  stance: conditional\n  text: (k)create accounts for the purpose of violating the Agreement, including, but not limited to, creating fake\n    accounts or for circumventing\
  \ account termination;\nagent_actions:\n  stance: prohibited\n  text: use any data mining or similar data gathering and extraction methods in connection with the Products and/or\n    Services;\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.foxit.com/llms.txt\n  x-probed: https://foxit.com\n"
source_yaml_url: https://artifacts.apis.io/foxit/ai-preferences/foxit-ai-preferences.yml
stated_fields:
- ai_use
- agent_onboarding
- agent_actions
summary_line: 3 quoted statements, read from Foxit eSign's own page on 2026-11-09.
synthetic: false
tags:
- E-Signature
- Document Management
- PDF
- Cloud APIs
- Enterprise Software
- Workflow Automation
---
