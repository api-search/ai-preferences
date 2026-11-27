---
api_specs:
- filename: garner-health-facilities-api-openapi.yml
  format: yaml
  label: Garner Health Facilities API
  slug: garner-health-facilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/garner-health/openapi/garner-health-facilities-api-openapi.yml
- filename: garner-health-professionals-api-openapi.yml
  format: yaml
  label: Garner Health Professionals API
  slug: garner-health-professionals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/garner-health/openapi/garner-health-professionals-api-openapi.yml
- filename: garner-health-provider-annotations-api-openapi.yml
  format: yaml
  label: Garner Health Provider Annotations API
  slug: garner-health-provider-annotations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/garner-health/openapi/garner-health-provider-annotations-api-openapi.yml
- filename: garner-health-providers-api-openapi.yml
  format: yaml
  label: Garner Health Providers API
  slug: garner-health-providers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/garner-health/openapi/garner-health-providers-api-openapi.yml
claim_count: 2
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
    stance: allowed
    text: The AI-powered portions of the Service may utilize large language models to process information.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://garnerhealth.com/llms.txt
    x-probed: https://garnerhealth.com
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
name: Garner Health
provenance_date: '2026-11-09'
provider_name: Garner Health
provider_slug: garner-health
slug: garner-health-ai-preferences
source_date: '2026-11-09'
source_filename: garner-health-ai-preferences.yml
source_heading: AI Preferences
source_page: https://garnerhealth.com/terms-and-conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Garner Health\naid: garner-health\nurl: https://garnerhealth.com/terms-and-conditions\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: The AI-powered portions of the Service may utilize large language models to process information.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: engage in or use any data mining, robots, scraping, or similar data gathering or extraction methods.\nagent_purchases:\n  stance: unstated\n  text: null\n\
  signals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://garnerhealth.com/llms.txt\n  x-probed: https://garnerhealth.com\n"
source_yaml_url: https://artifacts.apis.io/garner-health/ai-preferences/garner-health-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from Garner Health's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Healthcare
- Health Data
- Provider Directory
- Care Navigation
- Claims Analytics
- Health Plans
- Employee Benefits
---
