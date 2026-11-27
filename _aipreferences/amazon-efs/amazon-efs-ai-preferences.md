---
api_specs:
- filename: amazon-efs-mount-targets-api-openapi.yml
  format: yaml
  label: Amazon EFS Mount Targets API
  slug: amazon-efs-mount-targets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-efs/openapi/amazon-efs-mount-targets-api-openapi.yml
- filename: amazon-efs-filesystems-api-openapi.yml
  format: yaml
  label: Amazon EFS Filesystems API
  slug: amazon-efs-filesystems-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-efs/openapi/amazon-efs-filesystems-api-openapi.yml
- filename: amazon-efs-access-points-api-openapi.yml
  format: yaml
  label: Amazon EFS Efs Access Points API
  slug: amazon-efs-access-points-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-efs/openapi/amazon-efs-access-points-api-openapi.yml
- filename: amazon-efs-operations-api-openapi.yml
  format: yaml
  label: Amazon EFS Efs Operations API
  slug: amazon-efs-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-efs/openapi/amazon-efs-operations-api-openapi.yml
- filename: amazon-efs-policy-api-openapi.yml
  format: yaml
  label: Amazon EFS Efs Policy API
  slug: amazon-efs-policy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-efs/openapi/amazon-efs-policy-api-openapi.yml
- filename: amazon-efs-resource-tags-api-openapi.yml
  format: yaml
  label: Amazon EFS Efs Resource Tags API
  slug: amazon-efs-resource-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-efs/openapi/amazon-efs-resource-tags-api-openapi.yml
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
name: Amazon EFS
provenance_date: '2026-11-09'
provider_name: Amazon EFS
provider_slug: amazon-efs
slug: amazon-efs-ai-preferences
source_date: '2026-11-09'
source_filename: amazon-efs-ai-preferences.yml
source_heading: AI Preferences
source_page: https://aws.amazon.com/service-terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Amazon EFS\naid: amazon-efs\nurl: https://aws.amazon.com/service-terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: conditional\n  text: we may use and store your Amazon CloudWatch ML Content to develop and improve that functionality and its\n    underlying technologies\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url:\
  \ null\n  llms_txt_url: null\n  x-probed: https://aws.amazon.com\n"
source_yaml_url: https://artifacts.apis.io/amazon-efs/ai-preferences/amazon-efs-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from Amazon EFS's own page on 2026-11-09.
synthetic: false
tags:
- Amazon Web Services
- EFS
- Elastic File System
- File Storage
- NFS
- Serverless
- Storage
---
