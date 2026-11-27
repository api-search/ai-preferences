---
api_specs:
- filename: nanonets-external-integrations-api-openapi.yml
  format: yaml
  label: Nanonets External Integrations API
  slug: nanonets-external-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nanonets/openapi/nanonets-external-integrations-api-openapi.yml
- filename: nanonets-file-assignment-api-openapi.yml
  format: yaml
  label: Nanonets File Assignment API
  slug: nanonets-file-assignment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nanonets/openapi/nanonets-file-assignment-api-openapi.yml
- filename: nanonets-file-delete-api-openapi.yml
  format: yaml
  label: Nanonets File Delete API
  slug: nanonets-file-delete-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nanonets/openapi/nanonets-file-delete-api-openapi.yml
- filename: nanonets-file-export-api-openapi.yml
  format: yaml
  label: Nanonets File Export API
  slug: nanonets-file-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nanonets/openapi/nanonets-file-export-api-openapi.yml
- filename: nanonets-file-review-api-openapi.yml
  format: yaml
  label: Nanonets File Review API
  slug: nanonets-file-review-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nanonets/openapi/nanonets-file-review-api-openapi.yml
- filename: nanonets-file-update-api-openapi.yml
  format: yaml
  label: Nanonets File Update API
  slug: nanonets-file-update-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nanonets/openapi/nanonets-file-update-api-openapi.yml
- filename: nanonets-image-classification-predict-api-openapi.yml
  format: yaml
  label: Nanonets Image Classification Predict API
  slug: nanonets-image-classification-predict-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nanonets/openapi/nanonets-image-classification-predict-api-openapi.yml
- filename: nanonets-ocr-predict-api-openapi.yml
  format: yaml
  label: Nanonets OCR Predict API
  slug: nanonets-ocr-predict-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nanonets/openapi/nanonets-ocr-predict-api-openapi.yml
- filename: nanonets-ocr-retrieve-api-openapi.yml
  format: yaml
  label: Nanonets OCR Retrieve API
  slug: nanonets-ocr-retrieve-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nanonets/openapi/nanonets-ocr-retrieve-api-openapi.yml
- filename: nanonets-ocr-train-api-openapi.yml
  format: yaml
  label: Nanonets OCR Train API
  slug: nanonets-ocr-train-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nanonets/openapi/nanonets-ocr-train-api-openapi.yml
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
    llms_txt_url: null
    x-probed: https://www.nanonets.com
  train_ai:
    stance: unstated
    text: null
  train_genai:
    stance: prohibited
    text: Derived Data derived from Customer Data obtained via Google Workspace APIs or Microsoft APIs shall not be used to develop, train, or improve generalized artificial intelligence and/or machine learning models.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Nanonets
provenance_date: '2026-11-10'
provider_name: Nanonets
provider_slug: nanonets
slug: nanonets-ai-preferences
source_date: '2026-11-10'
source_filename: nanonets-ai-preferences.yml
source_heading: AI Preferences
source_page: https://legal.nanonets.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Nanonets\naid: nanonets\nurl: https://legal.nanonets.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: prohibited\n  text: Derived Data derived from Customer Data obtained via Google Workspace APIs or Microsoft APIs shall not be\n    used to develop, train, or improve generalized artificial intelligence and/or machine learning models.\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header:\
  \ false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.nanonets.com\n"
source_yaml_url: https://artifacts.apis.io/nanonets/ai-preferences/nanonets-ai-preferences.yml
stated_fields:
- train_genai
summary_line: 1 quoted statement, read from Nanonets's own page on 2026-11-10.
synthetic: false
tags:
- Artificial Intelligence
- OCR
- Document AI
- Intelligent Document Processing
- Data Extraction
- Workflow Automation
- Computer Vision
- No-Code
---
