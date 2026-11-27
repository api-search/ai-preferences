---
api_specs:
- filename: amazon-fargate-account-settings-api-openapi.yml
  format: yaml
  label: Amazon Fargate Account Settings API
  slug: amazon-fargate-account-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-fargate/openapi/amazon-fargate-account-settings-api-openapi.yml
- filename: amazon-fargate-clusters-api-openapi.yml
  format: yaml
  label: Amazon Fargate Clusters API
  slug: amazon-fargate-clusters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-fargate/openapi/amazon-fargate-clusters-api-openapi.yml
- filename: amazon-fargate-services-api-openapi.yml
  format: yaml
  label: Amazon Fargate Services API
  slug: amazon-fargate-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-fargate/openapi/amazon-fargate-services-api-openapi.yml
- filename: amazon-fargate-tagging-api-openapi.yml
  format: yaml
  label: Amazon Fargate Tagging API
  slug: amazon-fargate-tagging-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-fargate/openapi/amazon-fargate-tagging-api-openapi.yml
- filename: amazon-fargate-task-definitions-api-openapi.yml
  format: yaml
  label: Amazon Fargate Task Definitions API
  slug: amazon-fargate-task-definitions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-fargate/openapi/amazon-fargate-task-definitions-api-openapi.yml
- filename: amazon-fargate-tasks-api-openapi.yml
  format: yaml
  label: Amazon Fargate Tasks API
  slug: amazon-fargate-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-fargate/openapi/amazon-fargate-tasks-api-openapi.yml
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
    text: it’s your responsibility to ensure that your use complies with all applicable laws, rules, and regulations, and the AWS Responsible AI Policy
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
name: Amazon Fargate
provenance_date: '2026-11-09'
provider_name: Amazon Fargate
provider_slug: amazon-fargate
slug: amazon-fargate-ai-preferences
source_date: '2026-11-09'
source_filename: amazon-fargate-ai-preferences.yml
source_heading: AI Preferences
source_page: https://aws.amazon.com/service-terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Amazon Fargate\naid: amazon-fargate\nurl: https://aws.amazon.com/service-terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: conditional\n  text: we may use and store your Amazon CloudWatch ML Content to develop and improve that functionality and its\n    underlying technologies\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: it’s your responsibility to ensure that your use complies with all applicable laws, rules, and regulations,\n    and the AWS Responsible AI Policy\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance:\
  \ unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://aws.amazon.com\n"
source_yaml_url: https://artifacts.apis.io/amazon-fargate/ai-preferences/amazon-fargate-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
summary_line: 2 quoted statements, read from Amazon Fargate's own page on 2026-11-09.
synthetic: false
tags:
- Amazon Web Services
- Compute
- Containers
- ECS
- EKS
- Microservices
- Serverless
---
