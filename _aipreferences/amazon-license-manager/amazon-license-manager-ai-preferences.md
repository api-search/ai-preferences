---
api_specs:
- filename: amazon-license-manager-license-configurations-api-openapi.yml
  format: yaml
  label: Amazon License Manager License Configurations API
  slug: amazon-license-manager-license-configurations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-license-manager/openapi/amazon-license-manager-license-configurations-api-openapi.yml
- filename: amazon-license-manager-grant-api-openapi.yml
  format: yaml
  label: Amazon License Manager License Manager Grant API
  slug: amazon-license-manager-grant-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-license-manager/openapi/amazon-license-manager-grant-api-openapi.yml
- filename: amazon-license-manager-license-api-openapi.yml
  format: yaml
  label: Amazon License Manager License Manager License API
  slug: amazon-license-manager-license-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-license-manager/openapi/amazon-license-manager-license-api-openapi.yml
- filename: amazon-license-manager-license-asset-group-api-openapi.yml
  format: yaml
  label: Amazon License Manager License Manager License Asset Group API
  slug: amazon-license-manager-license-asset-group-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-license-manager/openapi/amazon-license-manager-license-asset-group-api-openapi.yml
- filename: amazon-license-manager-license-asset-ruleset-api-openapi.yml
  format: yaml
  label: Amazon License Manager License Manager License Asset Ruleset API
  slug: amazon-license-manager-license-asset-ruleset-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-license-manager/openapi/amazon-license-manager-license-asset-ruleset-api-openapi.yml
- filename: amazon-license-manager-license-conversion-task-api-openapi.yml
  format: yaml
  label: Amazon License Manager License Manager License Conversion Task API
  slug: amazon-license-manager-license-conversion-task-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-license-manager/openapi/amazon-license-manager-license-conversion-task-api-openapi.yml
- filename: amazon-license-manager-license-manager-report-generator-api-openapi.yml
  format: yaml
  label: Amazon License Manager License Manager License Manager Report Generator API
  slug: amazon-license-manager-license-manager-report-generator-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-license-manager/openapi/amazon-license-manager-license-manager-report-generator-api-openapi.yml
- filename: amazon-license-manager-operations-api-openapi.yml
  format: yaml
  label: Amazon License Manager License Manager Operations API
  slug: amazon-license-manager-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-license-manager/openapi/amazon-license-manager-operations-api-openapi.yml
- filename: amazon-license-manager-token-api-openapi.yml
  format: yaml
  label: Amazon License Manager License Manager Token API
  slug: amazon-license-manager-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-license-manager/openapi/amazon-license-manager-token-api-openapi.yml
- filename: amazon-license-manager-identity-provider-api-openapi.yml
  format: yaml
  label: Amazon License Manager License Manager Identity Provider API
  slug: amazon-license-manager-identity-provider-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-license-manager/openapi/amazon-license-manager-identity-provider-api-openapi.yml
- filename: amazon-license-manager-license-server-api-openapi.yml
  format: yaml
  label: Amazon License Manager License Manager License Server API
  slug: amazon-license-manager-license-server-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-license-manager/openapi/amazon-license-manager-license-server-api-openapi.yml
- filename: amazon-license-manager-subscription-api-openapi.yml
  format: yaml
  label: Amazon License Manager License Manager Subscription API
  slug: amazon-license-manager-subscription-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-license-manager/openapi/amazon-license-manager-subscription-api-openapi.yml
- filename: amazon-license-manager-user-api-openapi.yml
  format: yaml
  label: Amazon License Manager License Manager User API
  slug: amazon-license-manager-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-license-manager/openapi/amazon-license-manager-user-api-openapi.yml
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
name: Amazon License Manager
provenance_date: '2026-11-09'
provider_name: Amazon License Manager
provider_slug: amazon-license-manager
slug: amazon-license-manager-ai-preferences
source_date: '2026-11-09'
source_filename: amazon-license-manager-ai-preferences.yml
source_heading: AI Preferences
source_page: https://aws.amazon.com/service-terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Amazon License Manager\naid: amazon-license-manager\nurl: https://aws.amazon.com/service-terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: conditional\n  text: we may use and store your Amazon CloudWatch ML Content to develop and improve that functionality and its\n    underlying technologies\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals:\
  \ false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://aws.amazon.com\n"
source_yaml_url: https://artifacts.apis.io/amazon-license-manager/ai-preferences/amazon-license-manager-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from Amazon License Manager's own page on 2026-11-09.
synthetic: false
tags:
- Amazon Web Services
- Compliance
- Cost Management
- License Management
- Software Licensing
---
