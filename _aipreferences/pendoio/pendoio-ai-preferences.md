---
api_specs:
- filename: pendoio-account-api-openapi.yml
  format: yaml
  label: Pendo.io Account API
  slug: pendoio-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pendoio/openapi/pendoio-account-api-openapi.yml
- filename: pendoio-admin-api-openapi.yml
  format: yaml
  label: Pendo.io Admin API
  slug: pendoio-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pendoio/openapi/pendoio-admin-api-openapi.yml
- filename: pendoio-aggregation-api-openapi.yml
  format: yaml
  label: Pendo.io Aggregation API
  slug: pendoio-aggregation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pendoio/openapi/pendoio-aggregation-api-openapi.yml
- filename: pendoio-bulk-deletion-gdpr-ccpa-api-openapi.yml
  format: yaml
  label: Pendo.io Bulk Deletion (GDPR/CCPA) API
  slug: pendoio-bulk-deletion-gdpr-ccpa-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pendoio/openapi/pendoio-bulk-deletion-gdpr-ccpa-api-openapi.yml
- filename: pendoio-conversations-api-openapi.yml
  format: yaml
  label: Pendo.io Conversations API
  slug: pendoio-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pendoio/openapi/pendoio-conversations-api-openapi.yml
- filename: pendoio-data-sync-api-openapi.yml
  format: yaml
  label: Pendo.io Data Sync API
  slug: pendoio-data-sync-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pendoio/openapi/pendoio-data-sync-api-openapi.yml
- filename: pendoio-exclude-lists-servers-api-openapi.yml
  format: yaml
  label: Pendo.io Exclude Lists & Servers API
  slug: pendoio-exclude-lists-servers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pendoio/openapi/pendoio-exclude-lists-servers-api-openapi.yml
- filename: pendoio-feature-api-openapi.yml
  format: yaml
  label: Pendo.io Feature API
  slug: pendoio-feature-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pendoio/openapi/pendoio-feature-api-openapi.yml
- filename: pendoio-guide-api-openapi.yml
  format: yaml
  label: Pendo.io Guide API
  slug: pendoio-guide-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pendoio/openapi/pendoio-guide-api-openapi.yml
- filename: pendoio-listen-api-openapi.yml
  format: yaml
  label: Pendo.io Listen API
  slug: pendoio-listen-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pendoio/openapi/pendoio-listen-api-openapi.yml
- filename: pendoio-metadata-api-openapi.yml
  format: yaml
  label: Pendo.io Metadata API
  slug: pendoio-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pendoio/openapi/pendoio-metadata-api-openapi.yml
- filename: pendoio-page-api-openapi.yml
  format: yaml
  label: Pendo.io Page API
  slug: pendoio-page-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pendoio/openapi/pendoio-page-api-openapi.yml
- filename: pendoio-report-api-openapi.yml
  format: yaml
  label: Pendo.io Report API
  slug: pendoio-report-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pendoio/openapi/pendoio-report-api-openapi.yml
- filename: pendoio-segment-api-openapi.yml
  format: yaml
  label: Pendo.io Segment API
  slug: pendoio-segment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pendoio/openapi/pendoio-segment-api-openapi.yml
- filename: pendoio-track-api-openapi.yml
  format: yaml
  label: Pendo.io Track API
  slug: pendoio-track-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pendoio/openapi/pendoio-track-api-openapi.yml
- filename: pendoio-visitor-api-openapi.yml
  format: yaml
  label: Pendo.io Visitor API
  slug: pendoio-visitor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pendoio/openapi/pendoio-visitor-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: harvests, scrapes or collects any information from the Website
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
    llms_txt_url: https://www.pendo.io/llms.txt
    x-probed: https://www.pendo.io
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
name: Pendo.io
provenance_date: '2026-11-10'
provider_name: Pendo.io
provider_slug: pendoio
slug: pendoio-ai-preferences
source_date: '2026-11-10'
source_filename: pendoio-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.pendo.io/legal/terms-of-use/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Pendo.io\naid: pendoio\nurl: https://www.pendo.io/legal/terms-of-use/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: harvests, scrapes or collects any information from the Website\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.pendo.io/llms.txt\n  x-probed: https://www.pendo.io\n"
source_yaml_url: https://artifacts.apis.io/pendoio/ai-preferences/pendoio-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Pendo.io's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Product Analytics
- Product Experience
- Digital Adoption
- User Analytics
- In-App Guidance
- Customer Feedback
- Software-as-a-Service
---
