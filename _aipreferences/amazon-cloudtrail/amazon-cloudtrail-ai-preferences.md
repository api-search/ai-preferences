---
api_specs:
- filename: amazon-cloudtrail-event-data-stores-api-openapi.yml
  format: yaml
  label: Amazon CloudTrail Event Data Stores API
  slug: amazon-cloudtrail-event-data-stores-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-cloudtrail/openapi/amazon-cloudtrail-event-data-stores-api-openapi.yml
- filename: amazon-cloudtrail-events-api-openapi.yml
  format: yaml
  label: Amazon CloudTrail Events API
  slug: amazon-cloudtrail-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-cloudtrail/openapi/amazon-cloudtrail-events-api-openapi.yml
- filename: amazon-cloudtrail-trails-api-openapi.yml
  format: yaml
  label: Amazon CloudTrail Trails API
  slug: amazon-cloudtrail-trails-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-cloudtrail/openapi/amazon-cloudtrail-trails-api-openapi.yml
- filename: amazon-cloudtrail-channel-api-openapi.yml
  format: yaml
  label: Amazon CloudTrail Cloudtrail Channel API
  slug: amazon-cloudtrail-channel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-cloudtrail/openapi/amazon-cloudtrail-channel-api-openapi.yml
- filename: amazon-cloudtrail-dashboard-api-openapi.yml
  format: yaml
  label: Amazon CloudTrail Cloudtrail Dashboard API
  slug: amazon-cloudtrail-dashboard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-cloudtrail/openapi/amazon-cloudtrail-dashboard-api-openapi.yml
- filename: amazon-cloudtrail-import-api-openapi.yml
  format: yaml
  label: Amazon CloudTrail Cloudtrail Import API
  slug: amazon-cloudtrail-import-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-cloudtrail/openapi/amazon-cloudtrail-import-api-openapi.yml
- filename: amazon-cloudtrail-operations-api-openapi.yml
  format: yaml
  label: Amazon CloudTrail Cloudtrail Operations API
  slug: amazon-cloudtrail-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-cloudtrail/openapi/amazon-cloudtrail-operations-api-openapi.yml
- filename: amazon-cloudtrail-query-api-openapi.yml
  format: yaml
  label: Amazon CloudTrail Cloudtrail Query API
  slug: amazon-cloudtrail-query-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-cloudtrail/openapi/amazon-cloudtrail-query-api-openapi.yml
- filename: amazon-cloudtrail-resource-policy-api-openapi.yml
  format: yaml
  label: Amazon CloudTrail Cloudtrail Resource Policy API
  slug: amazon-cloudtrail-resource-policy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-cloudtrail/openapi/amazon-cloudtrail-resource-policy-api-openapi.yml
- filename: amazon-cloudtrail-tag-api-openapi.yml
  format: yaml
  label: Amazon CloudTrail Cloudtrail Tag API
  slug: amazon-cloudtrail-tag-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-cloudtrail/openapi/amazon-cloudtrail-tag-api-openapi.yml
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
    text: To improve performance, such services may use cross-region inference, using the optimal AWS Region to process your Content when running model inference.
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
name: Amazon CloudTrail
provenance_date: '2026-11-09'
provider_name: Amazon CloudTrail
provider_slug: amazon-cloudtrail
slug: amazon-cloudtrail-ai-preferences
source_date: '2026-11-09'
source_filename: amazon-cloudtrail-ai-preferences.yml
source_heading: AI Preferences
source_page: https://aws.amazon.com/service-terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Amazon CloudTrail\naid: amazon-cloudtrail\nurl: https://aws.amazon.com/service-terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: conditional\n  text: You may instruct AWS not to use and store your Amazon CloudWatch ML Content as described in the prior sentence\n    by configuring an AI services opt-out policy using AWS Organizations.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: To improve performance, such services may use cross-region inference, using the optimal AWS Region to process\n    your Content when running model inference.\nagent_onboarding:\n\
  \  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://aws.amazon.com\n"
source_yaml_url: https://artifacts.apis.io/amazon-cloudtrail/ai-preferences/amazon-cloudtrail-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
summary_line: 2 quoted statements, read from Amazon CloudTrail's own page on 2026-11-09.
synthetic: false
tags:
- Amazon Web Services
- Cloud Trail
- Audit
- Compliance
- Governance
- Security
---
