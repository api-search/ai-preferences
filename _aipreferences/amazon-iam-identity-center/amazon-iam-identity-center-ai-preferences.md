---
api_specs:
- filename: amazon-iam-identity-center-aws-single-sign-on-admin-api-openapi.yml
  format: yaml
  label: Amazon IAM Identity Center AWS Single Sign On Admin API
  slug: amazon-iam-identity-center-aws-single-sign-on-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-iam-identity-center/openapi/amazon-iam-identity-center-aws-single-sign-on-admin-api-openapi.yml
- filename: amazon-iam-identity-center-aws-sso-identity-store-api-openapi.yml
  format: yaml
  label: Amazon IAM Identity Center AWS SSO Identity Store API
  slug: amazon-iam-identity-center-aws-sso-identity-store-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-iam-identity-center/openapi/amazon-iam-identity-center-aws-sso-identity-store-api-openapi.yml
- filename: amazon-iam-identity-center-application-access-scope-api-openapi.yml
  format: yaml
  label: Amazon IAM Identity Center Iam Identity Center Application Access Scope API
  slug: amazon-iam-identity-center-application-access-scope-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-iam-identity-center/openapi/amazon-iam-identity-center-application-access-scope-api-openapi.yml
- filename: amazon-iam-identity-center-application-api-openapi.yml
  format: yaml
  label: Amazon IAM Identity Center Iam Identity Center Application API
  slug: amazon-iam-identity-center-application-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-iam-identity-center/openapi/amazon-iam-identity-center-application-api-openapi.yml
- filename: amazon-iam-identity-center-application-assignment-api-openapi.yml
  format: yaml
  label: Amazon IAM Identity Center Iam Identity Center Application Assignment API
  slug: amazon-iam-identity-center-application-assignment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-iam-identity-center/openapi/amazon-iam-identity-center-application-assignment-api-openapi.yml
- filename: amazon-iam-identity-center-application-authentication-method-api-openapi.yml
  format: yaml
  label: Amazon IAM Identity Center Iam Identity Center Application Authentication Method API
  slug: amazon-iam-identity-center-application-authentication-method-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-iam-identity-center/openapi/amazon-iam-identity-center-application-authentication-method-api-openapi.yml
- filename: amazon-iam-identity-center-application-grant-api-openapi.yml
  format: yaml
  label: Amazon IAM Identity Center Iam Identity Center Application Grant API
  slug: amazon-iam-identity-center-application-grant-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-iam-identity-center/openapi/amazon-iam-identity-center-application-grant-api-openapi.yml
- filename: amazon-iam-identity-center-identity-store-api-openapi.yml
  format: yaml
  label: Amazon IAM Identity Center Iam Identity Center Identity Store API
  slug: amazon-iam-identity-center-identity-store-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-iam-identity-center/openapi/amazon-iam-identity-center-identity-store-api-openapi.yml
- filename: amazon-iam-identity-center-instance-api-openapi.yml
  format: yaml
  label: Amazon IAM Identity Center Iam Identity Center Instance API
  slug: amazon-iam-identity-center-instance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-iam-identity-center/openapi/amazon-iam-identity-center-instance-api-openapi.yml
- filename: amazon-iam-identity-center-operations-api-openapi.yml
  format: yaml
  label: Amazon IAM Identity Center Iam Identity Center Operations API
  slug: amazon-iam-identity-center-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-iam-identity-center/openapi/amazon-iam-identity-center-operations-api-openapi.yml
- filename: amazon-iam-identity-center-region-api-openapi.yml
  format: yaml
  label: Amazon IAM Identity Center Iam Identity Center Region API
  slug: amazon-iam-identity-center-region-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-iam-identity-center/openapi/amazon-iam-identity-center-region-api-openapi.yml
- filename: amazon-iam-identity-center-trusted-token-issuer-api-openapi.yml
  format: yaml
  label: Amazon IAM Identity Center Iam Identity Center Trusted Token Issuer API
  slug: amazon-iam-identity-center-trusted-token-issuer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-iam-identity-center/openapi/amazon-iam-identity-center-trusted-token-issuer-api-openapi.yml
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
    stance: allowed
    text: such services may use cross-region inference, using the optimal AWS Region to process your Content when running model inference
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
name: Amazon IAM Identity Center
provenance_date: '2026-11-09'
provider_name: Amazon IAM Identity Center
provider_slug: amazon-iam-identity-center
slug: amazon-iam-identity-center-ai-preferences
source_date: '2026-11-09'
source_filename: amazon-iam-identity-center-ai-preferences.yml
source_heading: AI Preferences
source_page: https://aws.amazon.com/service-terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Amazon IAM Identity Center\naid: amazon-iam-identity-center\nurl: https://aws.amazon.com/service-terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: conditional\n  text: we may use and store your Amazon CloudWatch ML Content to develop and improve that functionality and its\n    underlying technologies\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: such services may use cross-region inference, using the optimal AWS Region to process your Content when\n    running model inference\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n\
  \  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://aws.amazon.com\n"
source_yaml_url: https://artifacts.apis.io/amazon-iam-identity-center/ai-preferences/amazon-iam-identity-center-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
summary_line: 2 quoted statements, read from Amazon IAM Identity Center's own page on 2026-11-09.
synthetic: false
tags:
- Access Control
- Authentication
- Amazon Web Services
- Identity and Access Management
- SSO
---
