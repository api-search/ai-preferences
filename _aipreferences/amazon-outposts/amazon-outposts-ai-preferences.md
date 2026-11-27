---
api_specs:
- filename: amazon-outposts-catalog-api-openapi.yml
  format: yaml
  label: Amazon Outposts Catalog API
  slug: amazon-outposts-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-outposts/openapi/amazon-outposts-catalog-api-openapi.yml
- filename: amazon-outposts-connections-api-openapi.yml
  format: yaml
  label: Amazon Outposts Connections API
  slug: amazon-outposts-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-outposts/openapi/amazon-outposts-connections-api-openapi.yml
- filename: amazon-outposts-list-orders-api-openapi.yml
  format: yaml
  label: Amazon Outposts List Orders API
  slug: amazon-outposts-list-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-outposts/openapi/amazon-outposts-list-orders-api-openapi.yml
- filename: amazon-outposts-orders-api-openapi.yml
  format: yaml
  label: Amazon Outposts Orders API
  slug: amazon-outposts-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-outposts/openapi/amazon-outposts-orders-api-openapi.yml
- filename: amazon-outposts-outposts-api-openapi.yml
  format: yaml
  label: Amazon Outposts API
  slug: amazon-outposts-outposts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-outposts/openapi/amazon-outposts-outposts-api-openapi.yml
- filename: amazon-outposts-sites-api-openapi.yml
  format: yaml
  label: Amazon Outposts Sites API
  slug: amazon-outposts-sites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-outposts/openapi/amazon-outposts-sites-api-openapi.yml
- filename: amazon-outposts-tags-api-openapi.yml
  format: yaml
  label: Amazon Outposts Tags API
  slug: amazon-outposts-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-outposts/openapi/amazon-outposts-tags-api-openapi.yml
- filename: amazon-outposts-capacity-api-openapi.yml
  format: yaml
  label: Amazon Outposts Outposts Capacity API
  slug: amazon-outposts-capacity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-outposts/openapi/amazon-outposts-capacity-api-openapi.yml
- filename: amazon-outposts-operations-api-openapi.yml
  format: yaml
  label: Amazon Outposts Outposts Operations API
  slug: amazon-outposts-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-outposts/openapi/amazon-outposts-operations-api-openapi.yml
- filename: amazon-outposts-quotes-api-openapi.yml
  format: yaml
  label: Amazon Outposts Outposts Quotes API
  slug: amazon-outposts-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-outposts/openapi/amazon-outposts-quotes-api-openapi.yml
- filename: amazon-outposts-s3outposts-api-openapi.yml
  format: yaml
  label: Amazon Outposts Outposts S3Outposts API
  slug: amazon-outposts-s3outposts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-outposts/openapi/amazon-outposts-s3outposts-api-openapi.yml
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
    stance: conditional
    text: To improve performance, such services may use cross-region inference, using the optimal AWS Region to process your Content when running model inference.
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
name: Amazon Outposts
provenance_date: '2026-11-09'
provider_name: Amazon Outposts
provider_slug: amazon-outposts
slug: amazon-outposts-ai-preferences
source_date: '2026-11-09'
source_filename: amazon-outposts-ai-preferences.yml
source_heading: AI Preferences
source_page: https://aws.amazon.com/service-terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Amazon Outposts\naid: amazon-outposts\nurl: https://aws.amazon.com/service-terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: conditional\n  text: we may use and store your Amazon CloudWatch ML Content to develop and improve that functionality and its\n    underlying technologies\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: To improve performance, such services may use cross-region inference, using the optimal AWS Region to process\n    your Content when running model inference.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n\
  \  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://aws.amazon.com\n"
source_yaml_url: https://artifacts.apis.io/amazon-outposts/ai-preferences/amazon-outposts-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
summary_line: 2 quoted statements, read from Amazon Outposts's own page on 2026-11-09.
synthetic: false
tags:
- Amazon Web Services
- Edge Computing
- Hybrid Cloud
- Infrastructure
- On-Premises
---
