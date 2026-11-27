---
api_specs:
- filename: amazon-appflow-connectors-api-openapi.yml
  format: yaml
  label: Amazon AppFlow Connectors API
  slug: amazon-appflow-connectors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-appflow/openapi/amazon-appflow-connectors-api-openapi.yml
- filename: amazon-appflow-flows-api-openapi.yml
  format: yaml
  label: Amazon AppFlow Flows API
  slug: amazon-appflow-flows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-appflow/openapi/amazon-appflow-flows-api-openapi.yml
- filename: amazon-appflow-tags-api-openapi.yml
  format: yaml
  label: Amazon AppFlow Tags API
  slug: amazon-appflow-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-appflow/openapi/amazon-appflow-tags-api-openapi.yml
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
name: Amazon AppFlow
provenance_date: '2026-11-09'
provider_name: Amazon AppFlow
provider_slug: amazon-appflow
slug: amazon-appflow-ai-preferences
source_date: '2026-11-09'
source_filename: amazon-appflow-ai-preferences.yml
source_heading: AI Preferences
source_page: https://aws.amazon.com/service-terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Amazon AppFlow\naid: amazon-appflow\nurl: https://aws.amazon.com/service-terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: conditional\n  text: You may instruct AWS not to use and store your Amazon CloudWatch ML Content as described in the prior sentence\n    by configuring an AI services opt-out policy using AWS Organizations.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n\
  \  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://aws.amazon.com\n"
source_yaml_url: https://artifacts.apis.io/amazon-appflow/ai-preferences/amazon-appflow-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from Amazon AppFlow's own page on 2026-11-09.
synthetic: false
tags:
- Amazon Web Services
- Connectors
- Dataflows
- Data Integration
- ETL
- Integration
- Software-as-a-Service
- Data Transfer
---
