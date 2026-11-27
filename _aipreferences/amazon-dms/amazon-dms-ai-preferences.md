---
api_specs:
- filename: amazon-dms-endpoints-api-openapi.yml
  format: yaml
  label: Amazon DMS Endpoints API
  slug: amazon-dms-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-dms/openapi/amazon-dms-endpoints-api-openapi.yml
- filename: amazon-dms-replication-instances-api-openapi.yml
  format: yaml
  label: Amazon DMS Replication Instances API
  slug: amazon-dms-replication-instances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-dms/openapi/amazon-dms-replication-instances-api-openapi.yml
- filename: amazon-dms-replication-tasks-api-openapi.yml
  format: yaml
  label: Amazon DMS Replication Tasks API
  slug: amazon-dms-replication-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-dms/openapi/amazon-dms-replication-tasks-api-openapi.yml
- filename: amazon-dms-aws-database-migration-service-api-openapi.yml
  format: yaml
  label: Amazon DMS AWS Database Migration Service API
  slug: amazon-dms-aws-database-migration-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-dms/openapi/amazon-dms-aws-database-migration-service-api-openapi.yml
- filename: amazon-dms-data-migration-api-openapi.yml
  format: yaml
  label: Amazon DMS Dms Data Migration API
  slug: amazon-dms-data-migration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-dms/openapi/amazon-dms-data-migration-api-openapi.yml
- filename: amazon-dms-data-provider-api-openapi.yml
  format: yaml
  label: Amazon DMS Dms Data Provider API
  slug: amazon-dms-data-provider-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-dms/openapi/amazon-dms-data-provider-api-openapi.yml
- filename: amazon-dms-instance-profile-api-openapi.yml
  format: yaml
  label: Amazon DMS Dms Instance Profile API
  slug: amazon-dms-instance-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-dms/openapi/amazon-dms-instance-profile-api-openapi.yml
- filename: amazon-dms-metadata-model-assessment-api-openapi.yml
  format: yaml
  label: Amazon DMS Dms Metadata Model Assessment API
  slug: amazon-dms-metadata-model-assessment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-dms/openapi/amazon-dms-metadata-model-assessment-api-openapi.yml
- filename: amazon-dms-metadata-model-conversion-api-openapi.yml
  format: yaml
  label: Amazon DMS Dms Metadata Model Conversion API
  slug: amazon-dms-metadata-model-conversion-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-dms/openapi/amazon-dms-metadata-model-conversion-api-openapi.yml
- filename: amazon-dms-metadata-model-creation-api-openapi.yml
  format: yaml
  label: Amazon DMS Dms Metadata Model Creation API
  slug: amazon-dms-metadata-model-creation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-dms/openapi/amazon-dms-metadata-model-creation-api-openapi.yml
- filename: amazon-dms-migration-project-api-openapi.yml
  format: yaml
  label: Amazon DMS Dms Migration Project API
  slug: amazon-dms-migration-project-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-dms/openapi/amazon-dms-migration-project-api-openapi.yml
- filename: amazon-dms-operations-api-openapi.yml
  format: yaml
  label: Amazon DMS Dms Operations API
  slug: amazon-dms-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-dms/openapi/amazon-dms-operations-api-openapi.yml
- filename: amazon-dms-replication-api-openapi.yml
  format: yaml
  label: Amazon DMS Dms Replication API
  slug: amazon-dms-replication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-dms/openapi/amazon-dms-replication-api-openapi.yml
- filename: amazon-dms-replication-config-api-openapi.yml
  format: yaml
  label: Amazon DMS Dms Replication Config API
  slug: amazon-dms-replication-config-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-dms/openapi/amazon-dms-replication-config-api-openapi.yml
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
name: Amazon DMS
provenance_date: '2026-11-09'
provider_name: Amazon DMS
provider_slug: amazon-dms
slug: amazon-dms-ai-preferences
source_date: '2026-11-09'
source_filename: amazon-dms-ai-preferences.yml
source_heading: AI Preferences
source_page: https://aws.amazon.com/service-terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Amazon DMS\naid: amazon-dms\nurl: https://aws.amazon.com/service-terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: To improve performance, such services may use cross-region inference, using the optimal AWS Region to process\n    your Content when running model inference.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals:\
  \ false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://aws.amazon.com\n"
source_yaml_url: https://artifacts.apis.io/amazon-dms/ai-preferences/amazon-dms-ai-preferences.yml
stated_fields:
- ai_use
summary_line: 1 quoted statement, read from Amazon DMS's own page on 2026-11-09.
synthetic: false
tags:
- Amazon Web Services
- Data Replication
- Database
- Database Migration
- Migration
---
