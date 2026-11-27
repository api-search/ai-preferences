---
api_specs:
- filename: amazon-serverless-application-repository-applications-api-openapi.yml
  format: yaml
  label: Amazon Serverless Application Repository Applications API
  slug: amazon-serverless-application-repository-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-serverless-application-repository/openapi/amazon-serverless-application-repository-applications-api-openapi.yml
- filename: amazon-serverless-application-repository-changesets-api-openapi.yml
  format: yaml
  label: Amazon Serverless Application Repository Changesets API
  slug: amazon-serverless-application-repository-changesets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-serverless-application-repository/openapi/amazon-serverless-application-repository-changesets-api-openapi.yml
- filename: amazon-serverless-application-repository-policies-api-openapi.yml
  format: yaml
  label: Amazon Serverless Application Repository Policies API
  slug: amazon-serverless-application-repository-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-serverless-application-repository/openapi/amazon-serverless-application-repository-policies-api-openapi.yml
- filename: amazon-serverless-application-repository-versions-api-openapi.yml
  format: yaml
  label: Amazon Serverless Application Repository Versions API
  slug: amazon-serverless-application-repository-versions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-serverless-application-repository/openapi/amazon-serverless-application-repository-versions-api-openapi.yml
- filename: amazon-serverless-application-repository-operations-api-openapi.yml
  format: yaml
  label: Amazon Serverless Application Repository Serverless Application Repository Operations API
  slug: amazon-serverless-application-repository-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-serverless-application-repository/openapi/amazon-serverless-application-repository-operations-api-openapi.yml
claim_count: 2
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
    stance: conditional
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
name: Amazon Serverless Application Repository
provenance_date: '2026-11-09'
provider_name: Amazon Serverless Application Repository
provider_slug: amazon-serverless-application-repository
slug: amazon-serverless-application-repository-ai-preferences
source_date: '2026-11-09'
source_filename: amazon-serverless-application-repository-ai-preferences.yml
source_heading: AI Preferences
source_page: https://aws.amazon.com/service-terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Amazon Serverless Application Repository\naid: amazon-serverless-application-repository\nurl: https://aws.amazon.com/service-terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: conditional\n  text: we may use and store your Amazon CloudWatch ML Content to develop and improve that functionality and its\n    underlying technologies\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: To improve performance, such services may use cross-region inference, using the optimal AWS Region to process\n    your Content when running model inference.\nagent_onboarding:\n\
  \  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://aws.amazon.com\n"
source_yaml_url: https://artifacts.apis.io/amazon-serverless-application-repository/ai-preferences/amazon-serverless-application-repository-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
summary_line: 2 quoted statements, read from Amazon Serverless Application Repository's own page on 2026-11-09.
synthetic: false
tags:
- Application Repository
- Amazon Web Services
- Lambda
- SAM
- Serverless
---
