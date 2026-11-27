---
api_specs:
- filename: amazon-privatelink-endpoint-connections-api-openapi.yml
  format: yaml
  label: Amazon PrivateLink Endpoint Connections API
  slug: amazon-privatelink-endpoint-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-privatelink/openapi/amazon-privatelink-endpoint-connections-api-openapi.yml
- filename: amazon-privatelink-endpoint-services-api-openapi.yml
  format: yaml
  label: Amazon PrivateLink Endpoint Services API
  slug: amazon-privatelink-endpoint-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-privatelink/openapi/amazon-privatelink-endpoint-services-api-openapi.yml
- filename: amazon-privatelink-principals-api-openapi.yml
  format: yaml
  label: Amazon PrivateLink Principals API
  slug: amazon-privatelink-principals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-privatelink/openapi/amazon-privatelink-principals-api-openapi.yml
- filename: amazon-privatelink-vpc-endpoints-api-openapi.yml
  format: yaml
  label: Amazon PrivateLink VPC Endpoints API
  slug: amazon-privatelink-vpc-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-privatelink/openapi/amazon-privatelink-vpc-endpoints-api-openapi.yml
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
name: Amazon PrivateLink
provenance_date: '2026-11-09'
provider_name: Amazon PrivateLink
provider_slug: amazon-privatelink
slug: amazon-privatelink-ai-preferences
source_date: '2026-11-09'
source_filename: amazon-privatelink-ai-preferences.yml
source_heading: AI Preferences
source_page: https://aws.amazon.com/service-terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Amazon PrivateLink\naid: amazon-privatelink\nurl: https://aws.amazon.com/service-terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: conditional\n  text: we may use and store your Amazon CloudWatch ML Content to develop and improve that functionality and its\n    underlying technologies\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n\
  \  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://aws.amazon.com\n"
source_yaml_url: https://artifacts.apis.io/amazon-privatelink/ai-preferences/amazon-privatelink-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from Amazon PrivateLink's own page on 2026-11-09.
synthetic: false
tags:
- Amazon Web Services
- Networking
- Private Connectivity
- Security
- VPC
- Zero Trust
- Endpoint Services
---
