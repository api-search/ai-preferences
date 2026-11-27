---
api_specs:
- filename: amazon-fault-injection-simulator-actions-api-openapi.yml
  format: yaml
  label: Amazon Fault Injection Simulator Actions API
  slug: amazon-fault-injection-simulator-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-fault-injection-simulator/openapi/amazon-fault-injection-simulator-actions-api-openapi.yml
- filename: amazon-fault-injection-simulator-experiment-templates-api-openapi.yml
  format: yaml
  label: Amazon Fault Injection Simulator Experiment Templates API
  slug: amazon-fault-injection-simulator-experiment-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-fault-injection-simulator/openapi/amazon-fault-injection-simulator-experiment-templates-api-openapi.yml
- filename: amazon-fault-injection-simulator-experiments-api-openapi.yml
  format: yaml
  label: Amazon Fault Injection Simulator Experiments API
  slug: amazon-fault-injection-simulator-experiments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-fault-injection-simulator/openapi/amazon-fault-injection-simulator-experiments-api-openapi.yml
- filename: amazon-fault-injection-simulator-safety-levers-api-openapi.yml
  format: yaml
  label: Amazon Fault Injection Simulator Safety Levers API
  slug: amazon-fault-injection-simulator-safety-levers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-fault-injection-simulator/openapi/amazon-fault-injection-simulator-safety-levers-api-openapi.yml
- filename: amazon-fault-injection-simulator-tagging-api-openapi.yml
  format: yaml
  label: Amazon Fault Injection Simulator Tagging API
  slug: amazon-fault-injection-simulator-tagging-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-fault-injection-simulator/openapi/amazon-fault-injection-simulator-tagging-api-openapi.yml
- filename: amazon-fault-injection-simulator-target-resource-types-api-openapi.yml
  format: yaml
  label: Amazon Fault Injection Simulator Target Resource Types API
  slug: amazon-fault-injection-simulator-target-resource-types-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-fault-injection-simulator/openapi/amazon-fault-injection-simulator-target-resource-types-api-openapi.yml
- filename: amazon-fault-injection-simulator-operations-api-openapi.yml
  format: yaml
  label: Amazon Fault Injection Simulator Fault Injection Simulator Operations API
  slug: amazon-fault-injection-simulator-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-fault-injection-simulator/openapi/amazon-fault-injection-simulator-operations-api-openapi.yml
- filename: amazon-fault-injection-simulator-targetaccountconfigurations-api-openapi.yml
  format: yaml
  label: Amazon Fault Injection Simulator Fault Injection Simulator Targetaccountconfigurations API
  slug: amazon-fault-injection-simulator-targetaccountconfigurations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-fault-injection-simulator/openapi/amazon-fault-injection-simulator-targetaccountconfigurations-api-openapi.yml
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
name: Amazon Fault Injection Simulator
provenance_date: '2026-11-09'
provider_name: Amazon Fault Injection Simulator
provider_slug: amazon-fault-injection-simulator
slug: amazon-fault-injection-simulator-ai-preferences
source_date: '2026-11-09'
source_filename: amazon-fault-injection-simulator-ai-preferences.yml
source_heading: AI Preferences
source_page: https://aws.amazon.com/service-terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Amazon Fault Injection Simulator\naid: amazon-fault-injection-simulator\nurl: https://aws.amazon.com/service-terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: conditional\n  text: You may instruct AWS not to use and store your Amazon CloudWatch ML Content as described in the prior sentence\n    by configuring an AI services opt-out policy using AWS Organizations.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance:\
  \ unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://aws.amazon.com\n"
source_yaml_url: https://artifacts.apis.io/amazon-fault-injection-simulator/ai-preferences/amazon-fault-injection-simulator-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from Amazon Fault Injection Simulator's own page on 2026-11-09.
synthetic: false
tags:
- Amazon Web Services
- Chaos Engineering
- DevOps
- Resilience Testing
---
