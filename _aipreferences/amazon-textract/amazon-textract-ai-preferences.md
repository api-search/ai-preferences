---
api_specs:
- filename: amazon-textract-async-operations-api-openapi.yml
  format: yaml
  label: Amazon Textract Async Operations API
  slug: amazon-textract-async-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-textract/openapi/amazon-textract-async-operations-api-openapi.yml
- filename: amazon-textract-document-analysis-api-openapi.yml
  format: yaml
  label: Amazon Textract Document Analysis API
  slug: amazon-textract-document-analysis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-textract/openapi/amazon-textract-document-analysis-api-openapi.yml
- filename: amazon-textract-expense-analysis-api-openapi.yml
  format: yaml
  label: Amazon Textract Expense Analysis API
  slug: amazon-textract-expense-analysis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-textract/openapi/amazon-textract-expense-analysis-api-openapi.yml
- filename: amazon-textract-id-analysis-api-openapi.yml
  format: yaml
  label: Amazon Textract ID Analysis API
  slug: amazon-textract-id-analysis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-textract/openapi/amazon-textract-id-analysis-api-openapi.yml
- filename: amazon-textract-text-detection-api-openapi.yml
  format: yaml
  label: Amazon Textract Text Detection API
  slug: amazon-textract-text-detection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-textract/openapi/amazon-textract-text-detection-api-openapi.yml
- filename: amazon-textract-adapter-api-openapi.yml
  format: yaml
  label: Amazon Textract Textract Adapter API
  slug: amazon-textract-adapter-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-textract/openapi/amazon-textract-adapter-api-openapi.yml
- filename: amazon-textract-adapter-version-api-openapi.yml
  format: yaml
  label: Amazon Textract Textract Adapter Version API
  slug: amazon-textract-adapter-version-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-textract/openapi/amazon-textract-adapter-version-api-openapi.yml
- filename: amazon-textract-operations-api-openapi.yml
  format: yaml
  label: Amazon Textract Textract Operations API
  slug: amazon-textract-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-textract/openapi/amazon-textract-operations-api-openapi.yml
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
    x-probed: https://aws.amazon.com
  train_ai:
    stance: conditional
    text: You may instruct AWS not to use and store your Amazon CloudWatch ML Content as described in the prior sentence by configuring an AI services opt-out policy using AWS Organizations.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Amazon Textract
provenance_date: '2026-11-09'
provider_name: Amazon Textract
provider_slug: amazon-textract
slug: amazon-textract-ai-preferences
source_date: '2026-11-09'
source_filename: amazon-textract-ai-preferences.yml
source_heading: AI Preferences
source_page: https://aws.amazon.com/service-terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Amazon Textract\naid: amazon-textract\nurl: https://aws.amazon.com/service-terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: conditional\n  text: You may instruct AWS not to use and store your Amazon CloudWatch ML Content as described in the prior sentence\n    by configuring an AI services opt-out policy using AWS Organizations.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n\
  \  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://aws.amazon.com\n"
source_yaml_url: https://artifacts.apis.io/amazon-textract/ai-preferences/amazon-textract-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from Amazon Textract's own page on 2026-11-09.
synthetic: false
tags:
- Amazon Web Services
- Document Processing
- Machine Learning
- OCR
---
