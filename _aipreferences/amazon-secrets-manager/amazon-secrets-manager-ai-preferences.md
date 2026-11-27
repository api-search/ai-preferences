---
api_specs:
- filename: amazon-secrets-manager-passwords-api-openapi.yml
  format: yaml
  label: Amazon Secrets Manager Passwords API
  slug: amazon-secrets-manager-passwords-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-secrets-manager/openapi/amazon-secrets-manager-passwords-api-openapi.yml
- filename: amazon-secrets-manager-rotation-api-openapi.yml
  format: yaml
  label: Amazon Secrets Manager Rotation API
  slug: amazon-secrets-manager-rotation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-secrets-manager/openapi/amazon-secrets-manager-rotation-api-openapi.yml
- filename: amazon-secrets-manager-secrets-api-openapi.yml
  format: yaml
  label: Amazon Secrets Manager Secrets API
  slug: amazon-secrets-manager-secrets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-secrets-manager/openapi/amazon-secrets-manager-secrets-api-openapi.yml
- filename: amazon-secrets-manager-amazon-secrets-manager-api-api-openapi.yml
  format: yaml
  label: Amazon Secrets Manager Amazon Secrets Manager API
  slug: amazon-secrets-manager-amazon-secrets-manager-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-secrets-manager/openapi/amazon-secrets-manager-amazon-secrets-manager-api-api-openapi.yml
- filename: amazon-secrets-manager-operations-api-openapi.yml
  format: yaml
  label: Amazon Secrets Manager Secrets Manager Operations API
  slug: amazon-secrets-manager-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-secrets-manager/openapi/amazon-secrets-manager-operations-api-openapi.yml
- filename: amazon-secrets-manager-resource-policy-api-openapi.yml
  format: yaml
  label: Amazon Secrets Manager Secrets Manager Resource Policy API
  slug: amazon-secrets-manager-resource-policy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-secrets-manager/openapi/amazon-secrets-manager-resource-policy-api-openapi.yml
- filename: amazon-secrets-manager-secret-value-api-openapi.yml
  format: yaml
  label: Amazon Secrets Manager Secrets Manager Secret Value API
  slug: amazon-secrets-manager-secret-value-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-secrets-manager/openapi/amazon-secrets-manager-secret-value-api-openapi.yml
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
    text: To improve performance, such services may use cross-region inference, using the optimal AWS Region to process your Content when running model inference.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://aws.amazon.com
  train_ai:
    stance: conditional
    text: we may use and store your Amazon CloudWatch ML Content to develop and improve that functionality and its underlying technologies
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Amazon Secrets Manager
provenance_date: '2026-11-09'
provider_name: Amazon Secrets Manager
provider_slug: amazon-secrets-manager
slug: amazon-secrets-manager-ai-preferences
source_date: '2026-11-09'
source_filename: amazon-secrets-manager-ai-preferences.yml
source_heading: AI Preferences
source_page: https://aws.amazon.com/service-terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Amazon Secrets Manager\naid: amazon-secrets-manager\nurl: https://aws.amazon.com/service-terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: conditional\n  text: we may use and store your Amazon CloudWatch ML Content to develop and improve that functionality and its\n    underlying technologies\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: To improve performance, such services may use cross-region inference, using the optimal AWS Region to process\n    your Content when running model inference.\nagent_onboarding:\n  stance: unstated\n  text: null\n\
  agent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://aws.amazon.com\n"
source_yaml_url: https://artifacts.apis.io/amazon-secrets-manager/ai-preferences/amazon-secrets-manager-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from Amazon Secrets Manager's own page on 2026-11-09.
synthetic: false
tags:
- Amazon Web Services
- Configuration
- Credentials
- Rotation
- Secrets
- Security
---
