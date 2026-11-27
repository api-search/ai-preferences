---
api_specs:
- filename: garner-facilities-api-openapi.yml
  format: yaml
  label: Garner Facilities API
  slug: garner-facilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/garner/openapi/garner-facilities-api-openapi.yml
- filename: garner-professionals-api-openapi.yml
  format: yaml
  label: Garner Professionals API
  slug: garner-professionals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/garner/openapi/garner-professionals-api-openapi.yml
- filename: garner-provider-annotations-api-openapi.yml
  format: yaml
  label: Garner Provider Annotations API
  slug: garner-provider-annotations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/garner/openapi/garner-provider-annotations-api-openapi.yml
- filename: garner-providers-api-openapi.yml
  format: yaml
  label: Garner Providers API
  slug: garner-providers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/garner/openapi/garner-providers-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: engage in or use any data mining, robots, scraping, or similar data gathering or extraction methods.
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
    llms_txt_url: https://garnerhealth.com/llms.txt
    x-probed: https://www.getgarner.com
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
name: Garner
provenance_date: '2026-11-09'
provider_name: Garner
provider_slug: garner
slug: garner-ai-preferences
source_date: '2026-11-09'
source_filename: garner-ai-preferences.yml
source_heading: AI Preferences
source_page: https://garnerhealth.com/terms-and-conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Garner\naid: garner\nurl: https://garnerhealth.com/terms-and-conditions\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: engage in or use any data mining, robots, scraping, or similar data gathering or extraction methods.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://garnerhealth.com/llms.txt\n\
  \  x-probed: https://www.getgarner.com\n"
source_yaml_url: https://artifacts.apis.io/garner/ai-preferences/garner-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Garner's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Health Tech
- Healthcare
- Provider Data
- Care Navigation
- Health Insurance
- Claims Analytics
- Provider Search
- Doctor Quality
---
