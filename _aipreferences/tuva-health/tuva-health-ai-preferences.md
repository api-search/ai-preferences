---
api_specs:
- filename: tuva-health-config-api-openapi.yml
  format: yaml
  label: Tuva Health Config API
  slug: tuva-health-config-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tuva-health/openapi/tuva-health-config-api-openapi.yml
- filename: tuva-health-data-sources-api-openapi.yml
  format: yaml
  label: Tuva Health Data Sources API
  slug: tuva-health-data-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tuva-health/openapi/tuva-health-data-sources-api-openapi.yml
- filename: tuva-health-health-check-api-openapi.yml
  format: yaml
  label: Tuva Health Check API
  slug: tuva-health-health-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tuva-health/openapi/tuva-health-health-check-api-openapi.yml
- filename: tuva-health-matches-api-openapi.yml
  format: yaml
  label: Tuva Health Matches API
  slug: tuva-health-matches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tuva-health/openapi/tuva-health-matches-api-openapi.yml
- filename: tuva-health-person-records-api-openapi.yml
  format: yaml
  label: Tuva Health Person Records API
  slug: tuva-health-person-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tuva-health/openapi/tuva-health-person-records-api-openapi.yml
- filename: tuva-health-persons-api-openapi.yml
  format: yaml
  label: Tuva Health Persons API
  slug: tuva-health-persons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tuva-health/openapi/tuva-health-persons-api-openapi.yml
- filename: tuva-health-potential-matches-api-openapi.yml
  format: yaml
  label: Tuva Health Potential Matches API
  slug: tuva-health-potential-matches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tuva-health/openapi/tuva-health-potential-matches-api-openapi.yml
- filename: tuva-health-users-api-openapi.yml
  format: yaml
  label: Tuva Health Users API
  slug: tuva-health-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tuva-health/openapi/tuva-health-users-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: conditional
    text: scrape it in a manner that materially burdens the service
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
    x-probed: https://www.tuvahealth.com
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
name: Tuva Health
provenance_date: '2026-11-10'
provider_name: Tuva Health
provider_slug: tuva-health
slug: tuva-health-ai-preferences
source_date: '2026-11-10'
source_filename: tuva-health-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.tuvahealth.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Tuva Health\naid: tuva-health\nurl: https://www.tuvahealth.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: scrape it in a manner that materially burdens the service\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.tuvahealth.com\n"
source_yaml_url: https://artifacts.apis.io/tuva-health/ai-preferences/tuva-health-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Tuva Health's own page on 2026-11-10.
synthetic: false
tags:
- Healthcare
- United States
- Health Data
- FHIR
- Interoperability
- Data Analytics
- Data Transformation
- Claims
- Open Source
- dbt
- EMPI
- Patient Matching
---
