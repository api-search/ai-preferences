---
api_specs:
- filename: amazon-dynamodb-batch-api-openapi.yml
  format: yaml
  label: Amazon DynamoDB Batch API
  slug: amazon-dynamodb-batch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-dynamodb/openapi/amazon-dynamodb-batch-api-openapi.yml
- filename: amazon-dynamodb-items-api-openapi.yml
  format: yaml
  label: Amazon DynamoDB Items API
  slug: amazon-dynamodb-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-dynamodb/openapi/amazon-dynamodb-items-api-openapi.yml
- filename: amazon-dynamodb-queries-api-openapi.yml
  format: yaml
  label: Amazon DynamoDB Queries API
  slug: amazon-dynamodb-queries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-dynamodb/openapi/amazon-dynamodb-queries-api-openapi.yml
- filename: amazon-dynamodb-tables-api-openapi.yml
  format: yaml
  label: Amazon DynamoDB Tables API
  slug: amazon-dynamodb-tables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-dynamodb/openapi/amazon-dynamodb-tables-api-openapi.yml
- filename: amazon-dynamodb-transactions-api-openapi.yml
  format: yaml
  label: Amazon DynamoDB Transactions API
  slug: amazon-dynamodb-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-dynamodb/openapi/amazon-dynamodb-transactions-api-openapi.yml
- filename: amazon-dynamodb-backups-api-openapi.yml
  format: yaml
  label: Amazon DynamoDB Dynamodb Backups API
  slug: amazon-dynamodb-backups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-dynamodb/openapi/amazon-dynamodb-backups-api-openapi.yml
- filename: amazon-dynamodb-contributor-insights-api-openapi.yml
  format: yaml
  label: Amazon DynamoDB Dynamodb Contributor Insights API
  slug: amazon-dynamodb-contributor-insights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-dynamodb/openapi/amazon-dynamodb-contributor-insights-api-openapi.yml
- filename: amazon-dynamodb-exports-imports-api-openapi.yml
  format: yaml
  label: Amazon DynamoDB Dynamodb Exports Imports API
  slug: amazon-dynamodb-exports-imports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-dynamodb/openapi/amazon-dynamodb-exports-imports-api-openapi.yml
- filename: amazon-dynamodb-global-tables-api-openapi.yml
  format: yaml
  label: Amazon DynamoDB Dynamodb Global Tables API
  slug: amazon-dynamodb-global-tables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-dynamodb/openapi/amazon-dynamodb-global-tables-api-openapi.yml
- filename: amazon-dynamodb-operations-api-openapi.yml
  format: yaml
  label: Amazon DynamoDB Dynamodb Operations API
  slug: amazon-dynamodb-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-dynamodb/openapi/amazon-dynamodb-operations-api-openapi.yml
- filename: amazon-dynamodb-resource-policies-api-openapi.yml
  format: yaml
  label: Amazon DynamoDB Dynamodb Resource Policies API
  slug: amazon-dynamodb-resource-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-dynamodb/openapi/amazon-dynamodb-resource-policies-api-openapi.yml
- filename: amazon-dynamodb-streams-kinesis-api-openapi.yml
  format: yaml
  label: Amazon DynamoDB Dynamodb Streams Kinesis API
  slug: amazon-dynamodb-streams-kinesis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-dynamodb/openapi/amazon-dynamodb-streams-kinesis-api-openapi.yml
- filename: amazon-dynamodb-tags-api-openapi.yml
  format: yaml
  label: Amazon DynamoDB Dynamodb Tags API
  slug: amazon-dynamodb-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-dynamodb/openapi/amazon-dynamodb-tags-api-openapi.yml
- filename: amazon-dynamodb-ttl-api-openapi.yml
  format: yaml
  label: Amazon DynamoDB Dynamodb Ttl API
  slug: amazon-dynamodb-ttl-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-dynamodb/openapi/amazon-dynamodb-ttl-api-openapi.yml
- filename: amazon-dynamodb-bulk-operation-api-openapi.yml
  format: yaml
  label: Amazon DynamoDB Dynamodb Bulk Operation API
  slug: amazon-dynamodb-bulk-operation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-dynamodb/openapi/amazon-dynamodb-bulk-operation-api-openapi.yml
- filename: amazon-dynamodb-cluster-api-openapi.yml
  format: yaml
  label: Amazon DynamoDB Dynamodb Cluster API
  slug: amazon-dynamodb-cluster-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-dynamodb/openapi/amazon-dynamodb-cluster-api-openapi.yml
- filename: amazon-dynamodb-parameter-group-api-openapi.yml
  format: yaml
  label: Amazon DynamoDB Dynamodb Parameter Group API
  slug: amazon-dynamodb-parameter-group-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-dynamodb/openapi/amazon-dynamodb-parameter-group-api-openapi.yml
- filename: amazon-dynamodb-subnet-group-api-openapi.yml
  format: yaml
  label: Amazon DynamoDB Dynamodb Subnet Group API
  slug: amazon-dynamodb-subnet-group-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-dynamodb/openapi/amazon-dynamodb-subnet-group-api-openapi.yml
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
name: Amazon DynamoDB
provenance_date: '2026-11-09'
provider_name: Amazon DynamoDB
provider_slug: amazon-dynamodb
slug: amazon-dynamodb-ai-preferences
source_date: '2026-11-09'
source_filename: amazon-dynamodb-ai-preferences.yml
source_heading: AI Preferences
source_page: https://aws.amazon.com/service-terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Amazon DynamoDB\naid: amazon-dynamodb\nurl: https://aws.amazon.com/service-terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: conditional\n  text: we may use and store your Amazon CloudWatch ML Content to develop and improve that functionality and its\n    underlying technologies\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: To improve performance, such services may use cross-region inference, using the optimal AWS Region to process\n    your Content when running model inference.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n\
  \  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://aws.amazon.com\n"
source_yaml_url: https://artifacts.apis.io/amazon-dynamodb/ai-preferences/amazon-dynamodb-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
summary_line: 2 quoted statements, read from Amazon DynamoDB's own page on 2026-11-09.
synthetic: false
tags:
- Amazon Web Services
- Database
- Document Store
- Key-Value Store
- NoSQL
- Serverless
---
