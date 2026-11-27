---
api_specs:
- filename: gcp-cloud-storage-anywherecaches-api-openapi.yml
  format: yaml
  label: Google Cloud Storage Anywhere Caches API
  slug: gcp-cloud-storage-anywherecaches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gcp-cloud-storage/openapi/gcp-cloud-storage-anywherecaches-api-openapi.yml
- filename: gcp-cloud-storage-bucketaccesscontrols-api-openapi.yml
  format: yaml
  label: Google Cloud Storage Bucket Access Controls API
  slug: gcp-cloud-storage-bucketaccesscontrols-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gcp-cloud-storage/openapi/gcp-cloud-storage-bucketaccesscontrols-api-openapi.yml
- filename: gcp-cloud-storage-buckets-api-openapi.yml
  format: yaml
  label: Google Cloud Storage Buckets API
  slug: gcp-cloud-storage-buckets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gcp-cloud-storage/openapi/gcp-cloud-storage-buckets-api-openapi.yml
- filename: gcp-cloud-storage-defaultobjectaccesscontrols-api-openapi.yml
  format: yaml
  label: Google Cloud Storage Default Object Access Controls API
  slug: gcp-cloud-storage-defaultobjectaccesscontrols-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gcp-cloud-storage/openapi/gcp-cloud-storage-defaultobjectaccesscontrols-api-openapi.yml
- filename: gcp-cloud-storage-folders-api-openapi.yml
  format: yaml
  label: Google Cloud Storage Folders API
  slug: gcp-cloud-storage-folders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gcp-cloud-storage/openapi/gcp-cloud-storage-folders-api-openapi.yml
- filename: gcp-cloud-storage-managedfolders-api-openapi.yml
  format: yaml
  label: Google Cloud Storage Managed Folders API
  slug: gcp-cloud-storage-managedfolders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gcp-cloud-storage/openapi/gcp-cloud-storage-managedfolders-api-openapi.yml
- filename: gcp-cloud-storage-notifications-api-openapi.yml
  format: yaml
  label: Google Cloud Storage Notifications API
  slug: gcp-cloud-storage-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gcp-cloud-storage/openapi/gcp-cloud-storage-notifications-api-openapi.yml
- filename: gcp-cloud-storage-objectaccesscontrols-api-openapi.yml
  format: yaml
  label: Google Cloud Storage Object Access Controls API
  slug: gcp-cloud-storage-objectaccesscontrols-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gcp-cloud-storage/openapi/gcp-cloud-storage-objectaccesscontrols-api-openapi.yml
- filename: gcp-cloud-storage-objects-api-openapi.yml
  format: yaml
  label: Google Cloud Storage Objects API
  slug: gcp-cloud-storage-objects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gcp-cloud-storage/openapi/gcp-cloud-storage-objects-api-openapi.yml
- filename: gcp-cloud-storage-operations-api-openapi.yml
  format: yaml
  label: Google Cloud Storage Operations API
  slug: gcp-cloud-storage-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gcp-cloud-storage/openapi/gcp-cloud-storage-operations-api-openapi.yml
- filename: gcp-cloud-storage-projects-api-openapi.yml
  format: yaml
  label: Google Cloud Storage Projects API
  slug: gcp-cloud-storage-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gcp-cloud-storage/openapi/gcp-cloud-storage-projects-api-openapi.yml
- filename: gcp-cloud-storage-rapidcaches-api-openapi.yml
  format: yaml
  label: Google Cloud Storage Rapid Caches API
  slug: gcp-cloud-storage-rapidcaches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gcp-cloud-storage/openapi/gcp-cloud-storage-rapidcaches-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: using automated means to access content from any of our services in violation of the machine-readable instructions on our web pages (for example, robots.txt files that disallow crawling, training, or other activities)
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
    x-probed: https://www.google.com
  train_ai:
    stance: prohibited
    text: using AI-generated content from our services to develop machine learning models or related AI technology
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Google Cloud Storage
provenance_date: '2026-11-09'
provider_name: Google Cloud Storage
provider_slug: gcp-cloud-storage
slug: gcp-cloud-storage-ai-preferences
source_date: '2026-11-09'
source_filename: gcp-cloud-storage-ai-preferences.yml
source_heading: AI Preferences
source_page: https://policies.google.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Google Cloud Storage\naid: gcp-cloud-storage\nurl: https://policies.google.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: using AI-generated content from our services to develop machine learning models or related AI technology\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: using automated means to access content from any of our services in violation of the machine-readable instructions\n    on our web pages (for example, robots.txt\
  \ files that disallow crawling, training, or other activities)\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.google.com\n"
source_yaml_url: https://artifacts.apis.io/gcp-cloud-storage/ai-preferences/gcp-cloud-storage-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Google Cloud Storage's own page on 2026-11-09.
synthetic: false
tags:
- Archival
- Backup
- Blob Storage
- Cloud Storage
- Data
- File Storage
- Google Cloud
- Object Storage
- Storage
---
