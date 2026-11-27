---
api_specs:
- filename: amazon-codedeploy-applications-api-openapi.yml
  format: yaml
  label: Amazon CodeDeploy Applications API
  slug: amazon-codedeploy-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-codedeploy/openapi/amazon-codedeploy-applications-api-openapi.yml
- filename: amazon-codedeploy-deployments-api-openapi.yml
  format: yaml
  label: Amazon CodeDeploy Deployments API
  slug: amazon-codedeploy-deployments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-codedeploy/openapi/amazon-codedeploy-deployments-api-openapi.yml
- filename: amazon-codedeploy-aws-codedeploy-api-openapi.yml
  format: yaml
  label: Amazon CodeDeploy AWS CodeDeploy API
  slug: amazon-codedeploy-aws-codedeploy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-codedeploy/openapi/amazon-codedeploy-aws-codedeploy-api-openapi.yml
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
    text: we may use and store your Amazon CloudWatch ML Content to develop and improve that functionality and its underlying technologies
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Amazon CodeDeploy
provenance_date: '2026-11-09'
provider_name: Amazon CodeDeploy
provider_slug: amazon-codedeploy
slug: amazon-codedeploy-ai-preferences
source_date: '2026-11-09'
source_filename: amazon-codedeploy-ai-preferences.yml
source_heading: AI Preferences
source_page: https://aws.amazon.com/service-terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Amazon CodeDeploy\naid: amazon-codedeploy\nurl: https://aws.amazon.com/service-terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: conditional\n  text: we may use and store your Amazon CloudWatch ML Content to develop and improve that functionality and its\n    underlying technologies\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n\
  \  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://aws.amazon.com\n"
source_yaml_url: https://artifacts.apis.io/amazon-codedeploy/ai-preferences/amazon-codedeploy-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from Amazon CodeDeploy's own page on 2026-11-09.
synthetic: false
tags:
- Amazon
- Amazon Web Services
- Deployment
- DevOps
- CI/CD
- Release Management
- Blue/Green Deployment
- Developer Tools
---
