---
api_specs:
- filename: amazon-codecatalyst-session-api-openapi.yml
  format: yaml
  label: Amazon CodeCatalyst Session API
  slug: amazon-codecatalyst-session-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-codecatalyst/openapi/amazon-codecatalyst-session-api-openapi.yml
- filename: amazon-codecatalyst-spaces-api-openapi.yml
  format: yaml
  label: Amazon CodeCatalyst Spaces API
  slug: amazon-codecatalyst-spaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-codecatalyst/openapi/amazon-codecatalyst-spaces-api-openapi.yml
- filename: amazon-codecatalyst-devenvironments-api-openapi.yml
  format: yaml
  label: Amazon CodeCatalyst Codecatalyst Devenvironments API
  slug: amazon-codecatalyst-devenvironments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-codecatalyst/openapi/amazon-codecatalyst-devenvironments-api-openapi.yml
- filename: amazon-codecatalyst-operations-api-openapi.yml
  format: yaml
  label: Amazon CodeCatalyst Codecatalyst Operations API
  slug: amazon-codecatalyst-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-codecatalyst/openapi/amazon-codecatalyst-operations-api-openapi.yml
- filename: amazon-codecatalyst-workflowruns-api-openapi.yml
  format: yaml
  label: Amazon CodeCatalyst Codecatalyst Workflowruns API
  slug: amazon-codecatalyst-workflowruns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-codecatalyst/openapi/amazon-codecatalyst-workflowruns-api-openapi.yml
- filename: amazon-codecatalyst-access-tokens-api-openapi.yml
  format: yaml
  label: Amazon CodeCatalyst Access Tokens API
  slug: amazon-codecatalyst-access-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-codecatalyst/openapi/amazon-codecatalyst-access-tokens-api-openapi.yml
- filename: amazon-codecatalyst-user-details-api-openapi.yml
  format: yaml
  label: Amazon CodeCatalyst User Details API
  slug: amazon-codecatalyst-user-details-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-codecatalyst/openapi/amazon-codecatalyst-user-details-api-openapi.yml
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
    stance: conditional
    text: 'Certain Services may incorporate generative AI features, powered by Amazon Bedrock, that enable you to use prompts to generate output, including: Amazon Bio Discovery, Amazon CloudWatch, Amazon CodeCatalyst'
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://aws.amazon.com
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
name: Amazon CodeCatalyst
provenance_date: '2026-11-09'
provider_name: Amazon CodeCatalyst
provider_slug: amazon-codecatalyst
slug: amazon-codecatalyst-ai-preferences
source_date: '2026-11-09'
source_filename: amazon-codecatalyst-ai-preferences.yml
source_heading: AI Preferences
source_page: https://aws.amazon.com/service-terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Amazon CodeCatalyst\naid: amazon-codecatalyst\nurl: https://aws.amazon.com/service-terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: 'Certain Services may incorporate generative AI features, powered by Amazon Bedrock, that enable you to\n    use prompts to generate output, including: Amazon Bio Discovery, Amazon CloudWatch, Amazon CodeCatalyst'\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance:\
  \ unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://aws.amazon.com\n"
source_yaml_url: https://artifacts.apis.io/amazon-codecatalyst/ai-preferences/amazon-codecatalyst-ai-preferences.yml
stated_fields:
- ai_use
summary_line: 1 quoted statement, read from Amazon CodeCatalyst's own page on 2026-11-09.
synthetic: false
tags:
- Amazon
- Amazon Web Services
- Developer Tools
- CI/CD
- Collaboration
- DevOps
- Version Control
---
