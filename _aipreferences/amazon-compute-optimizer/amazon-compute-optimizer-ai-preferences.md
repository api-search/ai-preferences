---
api_specs:
- filename: amazon-compute-optimizer-aws-compute-optimizer-api-openapi.yml
  format: yaml
  label: Amazon Compute Optimizer AWS Compute Optimizer API
  slug: amazon-compute-optimizer-aws-compute-optimizer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-compute-optimizer/openapi/amazon-compute-optimizer-aws-compute-optimizer-api-openapi.yml
- filename: amazon-compute-optimizer-operations-api-openapi.yml
  format: yaml
  label: Amazon Compute Optimizer Compute Optimizer Operations API
  slug: amazon-compute-optimizer-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-compute-optimizer/openapi/amazon-compute-optimizer-operations-api-openapi.yml
- filename: amazon-compute-optimizer-account-api-openapi.yml
  format: yaml
  label: Amazon Compute Optimizer Compute Optimizer Account API
  slug: amazon-compute-optimizer-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-compute-optimizer/openapi/amazon-compute-optimizer-account-api-openapi.yml
- filename: amazon-compute-optimizer-automation-event-api-openapi.yml
  format: yaml
  label: Amazon Compute Optimizer Compute Optimizer Automation Event API
  slug: amazon-compute-optimizer-automation-event-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-compute-optimizer/openapi/amazon-compute-optimizer-automation-event-api-openapi.yml
- filename: amazon-compute-optimizer-automation-rule-api-openapi.yml
  format: yaml
  label: Amazon Compute Optimizer Compute Optimizer Automation Rule API
  slug: amazon-compute-optimizer-automation-rule-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-compute-optimizer/openapi/amazon-compute-optimizer-automation-rule-api-openapi.yml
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
name: Amazon Compute Optimizer
provenance_date: '2026-11-09'
provider_name: Amazon Compute Optimizer
provider_slug: amazon-compute-optimizer
slug: amazon-compute-optimizer-ai-preferences
source_date: '2026-11-09'
source_filename: amazon-compute-optimizer-ai-preferences.yml
source_heading: AI Preferences
source_page: https://aws.amazon.com/service-terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Amazon Compute Optimizer\naid: amazon-compute-optimizer\nurl: https://aws.amazon.com/service-terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: conditional\n  text: we may use and store your Amazon CloudWatch ML Content to develop and improve that functionality and its\n    underlying technologies\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals:\
  \ false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://aws.amazon.com\n"
source_yaml_url: https://artifacts.apis.io/amazon-compute-optimizer/ai-preferences/amazon-compute-optimizer-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from Amazon Compute Optimizer's own page on 2026-11-09.
synthetic: false
tags:
- Amazon Web Services
- Cost Optimization
- FinOps
- Machine Learning
- Resource Recommendations
---
