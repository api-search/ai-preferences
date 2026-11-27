---
api_specs:
- filename: amazon-organizations-organizations-api-openapi.yml
  format: yaml
  label: Amazon Organizations API
  slug: amazon-organizations-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-organizations/openapi/amazon-organizations-organizations-api-openapi.yml
- filename: amazon-organizations-account-api-openapi.yml
  format: yaml
  label: Amazon Organizations Organizations Account API
  slug: amazon-organizations-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-organizations/openapi/amazon-organizations-account-api-openapi.yml
- filename: amazon-organizations-aws-service-access-api-openapi.yml
  format: yaml
  label: Amazon Organizations Organizations Aws Service Access API
  slug: amazon-organizations-aws-service-access-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-organizations/openapi/amazon-organizations-aws-service-access-api-openapi.yml
- filename: amazon-organizations-delegated-administrator-api-openapi.yml
  format: yaml
  label: Amazon Organizations Organizations Delegated Administrator API
  slug: amazon-organizations-delegated-administrator-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-organizations/openapi/amazon-organizations-delegated-administrator-api-openapi.yml
- filename: amazon-organizations-handshake-api-openapi.yml
  format: yaml
  label: Amazon Organizations Organizations Handshake API
  slug: amazon-organizations-handshake-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-organizations/openapi/amazon-organizations-handshake-api-openapi.yml
- filename: amazon-organizations-operations-api-openapi.yml
  format: yaml
  label: Amazon Organizations Organizations Operations API
  slug: amazon-organizations-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-organizations/openapi/amazon-organizations-operations-api-openapi.yml
- filename: amazon-organizations-organizational-unit-api-openapi.yml
  format: yaml
  label: Amazon Organizations Organizations Organizational Unit API
  slug: amazon-organizations-organizational-unit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-organizations/openapi/amazon-organizations-organizational-unit-api-openapi.yml
- filename: amazon-organizations-policy-api-openapi.yml
  format: yaml
  label: Amazon Organizations Organizations Policy API
  slug: amazon-organizations-policy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-organizations/openapi/amazon-organizations-policy-api-openapi.yml
- filename: amazon-organizations-resource-policy-api-openapi.yml
  format: yaml
  label: Amazon Organizations Organizations Resource Policy API
  slug: amazon-organizations-resource-policy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-organizations/openapi/amazon-organizations-resource-policy-api-openapi.yml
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
name: Amazon Organizations
provenance_date: '2026-11-09'
provider_name: Amazon Organizations
provider_slug: amazon-organizations
slug: amazon-organizations-ai-preferences
source_date: '2026-11-09'
source_filename: amazon-organizations-ai-preferences.yml
source_heading: AI Preferences
source_page: https://aws.amazon.com/service-terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Amazon Organizations\naid: amazon-organizations\nurl: https://aws.amazon.com/service-terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: conditional\n  text: we may use and store your Amazon CloudWatch ML Content to develop and improve that functionality and its\n    underlying technologies\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals:\
  \ false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://aws.amazon.com\n"
source_yaml_url: https://artifacts.apis.io/amazon-organizations/ai-preferences/amazon-organizations-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from Amazon Organizations's own page on 2026-11-09.
synthetic: false
tags:
- Account Management
- Amazon Web Services
- Consolidated Billing
- Governance
- Multi-Account
- Organization
- Policies
---
