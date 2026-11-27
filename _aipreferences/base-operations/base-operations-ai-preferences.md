---
api_specs:
- filename: base-operations-analytics-api-openapi.yml
  format: yaml
  label: Base Operations Analytics API
  slug: base-operations-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/base-operations/openapi/base-operations-analytics-api-openapi.yml
- filename: base-operations-base-score-api-openapi.yml
  format: yaml
  label: Base Operations Base Score API
  slug: base-operations-base-score-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/base-operations/openapi/base-operations-base-score-api-openapi.yml
- filename: base-operations-change-detection-api-openapi.yml
  format: yaml
  label: Base Operations Change Detection API
  slug: base-operations-change-detection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/base-operations/openapi/base-operations-change-detection-api-openapi.yml
- filename: base-operations-key-takeaways-api-openapi.yml
  format: yaml
  label: Base Operations Key Takeaways API
  slug: base-operations-key-takeaways-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/base-operations/openapi/base-operations-key-takeaways-api-openapi.yml
- filename: base-operations-public-charts-api-openapi.yml
  format: yaml
  label: Base Operations Public Charts API
  slug: base-operations-public-charts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/base-operations/openapi/base-operations-public-charts-api-openapi.yml
- filename: base-operations-radius-charts-api-openapi.yml
  format: yaml
  label: Base Operations Radius Charts API
  slug: base-operations-radius-charts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/base-operations/openapi/base-operations-radius-charts-api-openapi.yml
- filename: base-operations-saved-location-charts-api-openapi.yml
  format: yaml
  label: Base Operations Saved Location Charts API
  slug: base-operations-saved-location-charts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/base-operations/openapi/base-operations-saved-location-charts-api-openapi.yml
- filename: base-operations-saved-location-radius-charts-api-openapi.yml
  format: yaml
  label: Base Operations Saved Location Radius Charts API
  slug: base-operations-saved-location-radius-charts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/base-operations/openapi/base-operations-saved-location-radius-charts-api-openapi.yml
- filename: base-operations-saved-locations-api-openapi.yml
  format: yaml
  label: Base Operations Saved Locations API
  slug: base-operations-saved-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/base-operations/openapi/base-operations-saved-locations-api-openapi.yml
- filename: base-operations-source-categories-api-openapi.yml
  format: yaml
  label: Base Operations Source Categories API
  slug: base-operations-source-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/base-operations/openapi/base-operations-source-categories-api-openapi.yml
- filename: base-operations-threat-categories-api-openapi.yml
  format: yaml
  label: Base Operations Threat Categories API
  slug: base-operations-threat-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/base-operations/openapi/base-operations-threat-categories-api-openapi.yml
- filename: base-operations-threats-api-openapi.yml
  format: yaml
  label: Base Operations Threats API
  slug: base-operations-threats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/base-operations/openapi/base-operations-threats-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: (i) to spam, phish, pharm, pretext, spider, crawl, or scrape;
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
    x-probed: https://www.baseoperations.com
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
name: Base Operations
provenance_date: '2026-11-09'
provider_name: Base Operations
provider_slug: base-operations
slug: base-operations-ai-preferences
source_date: '2026-11-09'
source_filename: base-operations-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.baseoperations.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Base Operations\naid: base-operations\nurl: https://www.baseoperations.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: (i) to spam, phish, pharm, pretext, spider, crawl, or scrape;\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.baseoperations.com\n"
source_yaml_url: https://artifacts.apis.io/base-operations/ai-preferences/base-operations-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Base Operations's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Threat Intelligence
- Security
- Risk Management
- Physical Security
- Crime
- Geospatial
- Public Safety
- Risk Scoring
---
