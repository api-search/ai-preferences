---
api_specs:
- filename: amazon-datasync-amazon-datasync-rest-api-api-openapi.yml
  format: yaml
  label: Amazon DataSync Amazon DataSync REST API
  slug: amazon-datasync-amazon-datasync-rest-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-datasync/openapi/amazon-datasync-amazon-datasync-rest-api-api-openapi.yml
- filename: amazon-datasync-agent-api-openapi.yml
  format: yaml
  label: Amazon DataSync Datasync Agent API
  slug: amazon-datasync-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-datasync/openapi/amazon-datasync-agent-api-openapi.yml
- filename: amazon-datasync-location-azure-blob-api-openapi.yml
  format: yaml
  label: Amazon DataSync Datasync Location Azure Blob API
  slug: amazon-datasync-location-azure-blob-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-datasync/openapi/amazon-datasync-location-azure-blob-api-openapi.yml
- filename: amazon-datasync-location-ef-api-openapi.yml
  format: yaml
  label: Amazon DataSync Datasync Location Ef API
  slug: amazon-datasync-location-ef-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-datasync/openapi/amazon-datasync-location-ef-api-openapi.yml
- filename: amazon-datasync-location-fsx-lustre-api-openapi.yml
  format: yaml
  label: Amazon DataSync Datasync Location Fsx Lustre API
  slug: amazon-datasync-location-fsx-lustre-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-datasync/openapi/amazon-datasync-location-fsx-lustre-api-openapi.yml
- filename: amazon-datasync-location-fsx-ontap-api-openapi.yml
  format: yaml
  label: Amazon DataSync Datasync Location Fsx Ontap API
  slug: amazon-datasync-location-fsx-ontap-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-datasync/openapi/amazon-datasync-location-fsx-ontap-api-openapi.yml
- filename: amazon-datasync-location-fsx-open-zf-api-openapi.yml
  format: yaml
  label: Amazon DataSync Datasync Location Fsx Open Zf API
  slug: amazon-datasync-location-fsx-open-zf-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-datasync/openapi/amazon-datasync-location-fsx-open-zf-api-openapi.yml
- filename: amazon-datasync-location-fsx-window-api-openapi.yml
  format: yaml
  label: Amazon DataSync Datasync Location Fsx Window API
  slug: amazon-datasync-location-fsx-window-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-datasync/openapi/amazon-datasync-location-fsx-window-api-openapi.yml
- filename: amazon-datasync-location-hdf-api-openapi.yml
  format: yaml
  label: Amazon DataSync Datasync Location Hdf API
  slug: amazon-datasync-location-hdf-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-datasync/openapi/amazon-datasync-location-hdf-api-openapi.yml
- filename: amazon-datasync-location-nf-api-openapi.yml
  format: yaml
  label: Amazon DataSync Datasync Location Nf API
  slug: amazon-datasync-location-nf-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-datasync/openapi/amazon-datasync-location-nf-api-openapi.yml
- filename: amazon-datasync-location-object-storage-api-openapi.yml
  format: yaml
  label: Amazon DataSync Datasync Location Object Storage API
  slug: amazon-datasync-location-object-storage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-datasync/openapi/amazon-datasync-location-object-storage-api-openapi.yml
- filename: amazon-datasync-location-smb-api-openapi.yml
  format: yaml
  label: Amazon DataSync Datasync Location Smb API
  slug: amazon-datasync-location-smb-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-datasync/openapi/amazon-datasync-location-smb-api-openapi.yml
- filename: amazon-datasync-operations-api-openapi.yml
  format: yaml
  label: Amazon DataSync Datasync Operations API
  slug: amazon-datasync-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-datasync/openapi/amazon-datasync-operations-api-openapi.yml
- filename: amazon-datasync-task-execution-api-openapi.yml
  format: yaml
  label: Amazon DataSync Datasync Task Execution API
  slug: amazon-datasync-task-execution-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-datasync/openapi/amazon-datasync-task-execution-api-openapi.yml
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
name: Amazon DataSync
provenance_date: '2026-11-09'
provider_name: Amazon DataSync
provider_slug: amazon-datasync
slug: amazon-datasync-ai-preferences
source_date: '2026-11-09'
source_filename: amazon-datasync-ai-preferences.yml
source_heading: AI Preferences
source_page: https://aws.amazon.com/service-terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Amazon DataSync\naid: amazon-datasync\nurl: https://aws.amazon.com/service-terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: conditional\n  text: we may use and store your Amazon CloudWatch ML Content to develop and improve that functionality and its\n    underlying technologies\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n\
  \  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://aws.amazon.com\n"
source_yaml_url: https://artifacts.apis.io/amazon-datasync/ai-preferences/amazon-datasync-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from Amazon DataSync's own page on 2026-11-09.
synthetic: false
tags:
- Amazon Web Services
- Data Transfer
- Migration
- Storage
- Automation
- Hybrid Cloud
---
