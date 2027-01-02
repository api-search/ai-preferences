---
api_specs:
- filename: amazon-elasticache-amazon-elasticache-api-api-openapi.yml
  format: yaml
  label: Amazon ElastiCache Amazon ElastiCache API
  slug: amazon-elasticache-amazon-elasticache-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-elasticache/openapi/amazon-elasticache-amazon-elasticache-api-api-openapi.yml
- filename: amazon-elasticache-cache-parameter-group-api-openapi.yml
  format: yaml
  label: Amazon ElastiCache Elasticache Cache Parameter Group API
  slug: amazon-elasticache-cache-parameter-group-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-elasticache/openapi/amazon-elasticache-cache-parameter-group-api-openapi.yml
- filename: amazon-elasticache-cache-security-group-api-openapi.yml
  format: yaml
  label: Amazon ElastiCache Elasticache Cache Security Group API
  slug: amazon-elasticache-cache-security-group-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-elasticache/openapi/amazon-elasticache-cache-security-group-api-openapi.yml
- filename: amazon-elasticache-cache-subnet-group-api-openapi.yml
  format: yaml
  label: Amazon ElastiCache Elasticache Cache Subnet Group API
  slug: amazon-elasticache-cache-subnet-group-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-elasticache/openapi/amazon-elasticache-cache-subnet-group-api-openapi.yml
- filename: amazon-elasticache-global-replication-group-api-openapi.yml
  format: yaml
  label: Amazon ElastiCache Elasticache Global Replication Group API
  slug: amazon-elasticache-global-replication-group-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-elasticache/openapi/amazon-elasticache-global-replication-group-api-openapi.yml
- filename: amazon-elasticache-migration-api-openapi.yml
  format: yaml
  label: Amazon ElastiCache Elasticache Migration API
  slug: amazon-elasticache-migration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-elasticache/openapi/amazon-elasticache-migration-api-openapi.yml
- filename: amazon-elasticache-operations-api-openapi.yml
  format: yaml
  label: Amazon ElastiCache Elasticache Operations API
  slug: amazon-elasticache-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-elasticache/openapi/amazon-elasticache-operations-api-openapi.yml
- filename: amazon-elasticache-serverless-cache-api-openapi.yml
  format: yaml
  label: Amazon ElastiCache Elasticache Serverless Cache API
  slug: amazon-elasticache-serverless-cache-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-elasticache/openapi/amazon-elasticache-serverless-cache-api-openapi.yml
- filename: amazon-elasticache-serverless-cache-snapshot-api-openapi.yml
  format: yaml
  label: Amazon ElastiCache Elasticache Serverless Cache Snapshot API
  slug: amazon-elasticache-serverless-cache-snapshot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-elasticache/openapi/amazon-elasticache-serverless-cache-snapshot-api-openapi.yml
- filename: amazon-elasticache-snapshot-api-openapi.yml
  format: yaml
  label: Amazon ElastiCache Elasticache Snapshot API
  slug: amazon-elasticache-snapshot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-elasticache/openapi/amazon-elasticache-snapshot-api-openapi.yml
- filename: amazon-elasticache-tag-api-openapi.yml
  format: yaml
  label: Amazon ElastiCache Elasticache Tag API
  slug: amazon-elasticache-tag-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-elasticache/openapi/amazon-elasticache-tag-api-openapi.yml
- filename: amazon-elasticache-update-action-api-openapi.yml
  format: yaml
  label: Amazon ElastiCache Elasticache Update Action API
  slug: amazon-elasticache-update-action-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-elasticache/openapi/amazon-elasticache-update-action-api-openapi.yml
- filename: amazon-elasticache-user-api-openapi.yml
  format: yaml
  label: Amazon ElastiCache Elasticache User API
  slug: amazon-elasticache-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-elasticache/openapi/amazon-elasticache-user-api-openapi.yml
- filename: amazon-elasticache-user-group-api-openapi.yml
  format: yaml
  label: Amazon ElastiCache Elasticache User Group API
  slug: amazon-elasticache-user-group-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-elasticache/openapi/amazon-elasticache-user-group-api-openapi.yml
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
name: Amazon ElastiCache
provenance_date: '2026-11-09'
provider_name: Amazon ElastiCache
provider_slug: amazon-elasticache
slug: amazon-elasticache-ai-preferences
source_date: '2026-11-09'
source_filename: amazon-elasticache-ai-preferences.yml
source_heading: AI Preferences
source_page: https://aws.amazon.com/service-terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Amazon ElastiCache\naid: amazon-elasticache\nurl: https://aws.amazon.com/service-terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: conditional\n  text: we may use and store your Amazon CloudWatch ML Content to develop and improve that functionality and its\n    underlying technologies\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: To improve performance, such services may use cross-region inference, using the optimal AWS Region to process\n    your Content when running model inference.\nagent_onboarding:\n  stance: unstated\n  text: null\n\
  agent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://aws.amazon.com\n"
source_yaml_url: https://artifacts.apis.io/amazon-elasticache/ai-preferences/amazon-elasticache-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
summary_line: 2 quoted statements, read from Amazon ElastiCache's own page on 2026-11-09.
synthetic: false
tags:
- Amazon Web Services
- Caching
- Database
- Elasti Cache
- In-Memory
- Memcached
- Redis
---
