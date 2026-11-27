---
api_specs:
- filename: parseforme-webhooks-api-openapi.yml
  format: yaml
  label: ParseForMe Webhooks API
  slug: parseforme-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parseforme/openapi/parseforme-webhooks-api-openapi.yml
- filename: parseforme-document-types-api-openapi.yml
  format: yaml
  label: ParseForMe Document Types API
  slug: parseforme-document-types-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parseforme/openapi/parseforme-document-types-api-openapi.yml
- filename: parseforme-documents-api-openapi.yml
  format: yaml
  label: ParseForMe Documents API
  slug: parseforme-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parseforme/openapi/parseforme-documents-api-openapi.yml
- filename: parseforme-me-api-openapi.yml
  format: yaml
  label: ParseForMe Me API
  slug: parseforme-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parseforme/openapi/parseforme-me-api-openapi.yml
- filename: parseforme-meta-api-openapi.yml
  format: yaml
  label: ParseForMe Meta API
  slug: parseforme-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parseforme/openapi/parseforme-meta-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use it to build a competing dataset by scraping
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
    content_signals: true
    llms_txt_url: https://parseforme.com/llms.txt
    x-probed: https://www.parseforme.com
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
name: ParseForMe
provenance_date: '2026-11-10'
provider_name: ParseForMe
provider_slug: parseforme
slug: parseforme-ai-preferences
source_date: '2026-11-10'
source_filename: parseforme-ai-preferences.yml
source_heading: AI Preferences
source_page: https://parseforme.com/legal/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: ParseForMe\naid: parseforme\nurl: https://parseforme.com/legal/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use it to build a competing dataset by scraping\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://parseforme.com/llms.txt\n  x-probed: https://www.parseforme.com\n"
source_yaml_url: https://artifacts.apis.io/parseforme/ai-preferences/parseforme-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from ParseForMe's own page on 2026-11-10.
synthetic: false
tags:
- Document Parsing
- OCR
- Data Extraction
- Document AI
- Intelligent Document Processing
- Invoices
- Bank Statements
- Receipts
- Resume
- PDF
- Webhook
- REST
---
