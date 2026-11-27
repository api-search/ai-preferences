---
api_specs:
- filename: amazon-migration-hub-aws-migration-hub-api-openapi.yml
  format: yaml
  label: Amazon Migration Hub AWS Migration Hub API
  slug: amazon-migration-hub-aws-migration-hub-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-migration-hub/openapi/amazon-migration-hub-aws-migration-hub-api-openapi.yml
- filename: amazon-migration-hub-operations-api-openapi.yml
  format: yaml
  label: Amazon Migration Hub Migration Hub Operations API
  slug: amazon-migration-hub-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-migration-hub/openapi/amazon-migration-hub-operations-api-openapi.yml
- filename: amazon-migration-hub-source-resource-api-openapi.yml
  format: yaml
  label: Amazon Migration Hub Migration Hub Source Resource API
  slug: amazon-migration-hub-source-resource-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-migration-hub/openapi/amazon-migration-hub-source-resource-api-openapi.yml
- filename: amazon-migration-hub-applications-api-openapi.yml
  format: yaml
  label: Amazon Migration Hub Migration Hub Applications API
  slug: amazon-migration-hub-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-migration-hub/openapi/amazon-migration-hub-applications-api-openapi.yml
- filename: amazon-migration-hub-environments-api-openapi.yml
  format: yaml
  label: Amazon Migration Hub Migration Hub Environments API
  slug: amazon-migration-hub-environments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-migration-hub/openapi/amazon-migration-hub-environments-api-openapi.yml
- filename: amazon-migration-hub-home-region-control-api-openapi.yml
  format: yaml
  label: Amazon Migration Hub Migration Hub Home Region Control API
  slug: amazon-migration-hub-home-region-control-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-migration-hub/openapi/amazon-migration-hub-home-region-control-api-openapi.yml
- filename: amazon-migration-hub-migrationworkflow-api-openapi.yml
  format: yaml
  label: Amazon Migration Hub Migration Hub Migrationworkflow API
  slug: amazon-migration-hub-migrationworkflow-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-migration-hub/openapi/amazon-migration-hub-migrationworkflow-api-openapi.yml
- filename: amazon-migration-hub-routes-api-openapi.yml
  format: yaml
  label: Amazon Migration Hub Migration Hub Routes API
  slug: amazon-migration-hub-routes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-migration-hub/openapi/amazon-migration-hub-routes-api-openapi.yml
- filename: amazon-migration-hub-services-api-openapi.yml
  format: yaml
  label: Amazon Migration Hub Migration Hub Services API
  slug: amazon-migration-hub-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-migration-hub/openapi/amazon-migration-hub-services-api-openapi.yml
- filename: amazon-migration-hub-tags-api-openapi.yml
  format: yaml
  label: Amazon Migration Hub Migration Hub Tags API
  slug: amazon-migration-hub-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-migration-hub/openapi/amazon-migration-hub-tags-api-openapi.yml
- filename: amazon-migration-hub-template-api-openapi.yml
  format: yaml
  label: Amazon Migration Hub Migration Hub Template API
  slug: amazon-migration-hub-template-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-migration-hub/openapi/amazon-migration-hub-template-api-openapi.yml
- filename: amazon-migration-hub-workflowstep-api-openapi.yml
  format: yaml
  label: Amazon Migration Hub Migration Hub Workflowstep API
  slug: amazon-migration-hub-workflowstep-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-migration-hub/openapi/amazon-migration-hub-workflowstep-api-openapi.yml
- filename: amazon-migration-hub-workflowstepgroup-api-openapi.yml
  format: yaml
  label: Amazon Migration Hub Migration Hub Workflowstepgroup API
  slug: amazon-migration-hub-workflowstepgroup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-migration-hub/openapi/amazon-migration-hub-workflowstepgroup-api-openapi.yml
- filename: amazon-migration-hub-resource-policy-api-openapi.yml
  format: yaml
  label: Amazon Migration Hub Resource Policy API
  slug: amazon-migration-hub-resource-policy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-migration-hub/openapi/amazon-migration-hub-resource-policy-api-openapi.yml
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
    text: Certain Services may incorporate generative AI features, powered by Amazon Bedrock, that enable you to use prompts to generate output
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://docs.aws.amazon.com/llms.txt
    x-probed: https://docs.aws.amazon.com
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
name: Amazon Migration Hub
provenance_date: '2026-11-09'
provider_name: Amazon Migration Hub
provider_slug: amazon-migration-hub
slug: amazon-migration-hub-ai-preferences
source_date: '2026-11-09'
source_filename: amazon-migration-hub-ai-preferences.yml
source_heading: AI Preferences
source_page: https://aws.amazon.com/service-terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Amazon Migration Hub\naid: amazon-migration-hub\nurl: https://aws.amazon.com/service-terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: conditional\n  text: we may use and store your Amazon CloudWatch ML Content to develop and improve that functionality and its\n    underlying technologies\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Certain Services may incorporate generative AI features, powered by Amazon Bedrock, that enable you to use\n    prompts to generate output\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance:\
  \ unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://docs.aws.amazon.com/llms.txt\n  x-probed: https://docs.aws.amazon.com\n"
source_yaml_url: https://artifacts.apis.io/amazon-migration-hub/ai-preferences/amazon-migration-hub-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
summary_line: 2 quoted statements, read from Amazon Migration Hub's own page on 2026-11-09.
synthetic: false
tags:
- Amazon Web Services
- Migration
- Cloud Migration
- Cloud
---
