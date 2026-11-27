---
api_specs:
- filename: amazon-resilience-hub-applications-api-openapi.yml
  format: yaml
  label: Amazon Resilience Hub Applications API
  slug: amazon-resilience-hub-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-resilience-hub/openapi/amazon-resilience-hub-applications-api-openapi.yml
- filename: amazon-resilience-hub-assessments-api-openapi.yml
  format: yaml
  label: Amazon Resilience Hub Assessments API
  slug: amazon-resilience-hub-assessments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-resilience-hub/openapi/amazon-resilience-hub-assessments-api-openapi.yml
- filename: amazon-resilience-hub-recommendations-api-openapi.yml
  format: yaml
  label: Amazon Resilience Hub Recommendations API
  slug: amazon-resilience-hub-recommendations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-resilience-hub/openapi/amazon-resilience-hub-recommendations-api-openapi.yml
- filename: amazon-resilience-hub-resiliency-policies-api-openapi.yml
  format: yaml
  label: Amazon Resilience Hub Resiliency Policies API
  slug: amazon-resilience-hub-resiliency-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-resilience-hub/openapi/amazon-resilience-hub-resiliency-policies-api-openapi.yml
- filename: amazon-resilience-hub-resource-management-api-openapi.yml
  format: yaml
  label: Amazon Resilience Hub Resource Management API
  slug: amazon-resilience-hub-resource-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-resilience-hub/openapi/amazon-resilience-hub-resource-management-api-openapi.yml
- filename: amazon-resilience-hub-tags-api-openapi.yml
  format: yaml
  label: Amazon Resilience Hub Tags API
  slug: amazon-resilience-hub-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-resilience-hub/openapi/amazon-resilience-hub-tags-api-openapi.yml
- filename: amazon-resilience-hub-operations-api-openapi.yml
  format: yaml
  label: Amazon Resilience Hub Resilience Hub Operations API
  slug: amazon-resilience-hub-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-resilience-hub/openapi/amazon-resilience-hub-operations-api-openapi.yml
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
    stance: conditional
    text: To improve performance, such services may use cross-region inference, using the optimal AWS Region to process your Content when running model inference.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://aws.amazon.com
  train_ai:
    stance: unstated
    text: null
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Amazon Resilience Hub
provenance_date: '2026-11-09'
provider_name: Amazon Resilience Hub
provider_slug: amazon-resilience-hub
slug: amazon-resilience-hub-ai-preferences
source_date: '2026-11-09'
source_filename: amazon-resilience-hub-ai-preferences.yml
source_heading: AI Preferences
source_page: https://aws.amazon.com/service-terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Amazon Resilience Hub\naid: amazon-resilience-hub\nurl: https://aws.amazon.com/service-terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: To improve performance, such services may use cross-region inference, using the optimal AWS Region to process\n    your Content when running model inference.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header:\
  \ false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://aws.amazon.com\n"
source_yaml_url: https://artifacts.apis.io/amazon-resilience-hub/ai-preferences/amazon-resilience-hub-ai-preferences.yml
stated_fields:
- ai_use
summary_line: 1 quoted statement, read from Amazon Resilience Hub's own page on 2026-11-09.
synthetic: false
tags:
- Amazon Web Services
- Disaster Recovery
- High Availability
- Resilience
---
