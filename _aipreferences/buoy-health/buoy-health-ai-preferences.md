---
api_specs:
- filename: buoy-health-complaints-api-openapi.yml
  format: yaml
  label: Buoy Health Complaints API
  slug: buoy-health-complaints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/buoy-health/openapi/buoy-health-complaints-api-openapi.yml
- filename: buoy-health-intents-api-openapi.yml
  format: yaml
  label: Buoy Health Intents API
  slug: buoy-health-intents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/buoy-health/openapi/buoy-health-intents-api-openapi.yml
- filename: buoy-health-interviews-api-openapi.yml
  format: yaml
  label: Buoy Health Interviews API
  slug: buoy-health-interviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/buoy-health/openapi/buoy-health-interviews-api-openapi.yml
- filename: buoy-health-queries-api-openapi.yml
  format: yaml
  label: Buoy Health Queries API
  slug: buoy-health-queries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/buoy-health/openapi/buoy-health-queries-api-openapi.yml
- filename: buoy-health-questions-api-openapi.yml
  format: yaml
  label: Buoy Health Questions API
  slug: buoy-health-questions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/buoy-health/openapi/buoy-health-questions-api-openapi.yml
- filename: buoy-health-results-api-openapi.yml
  format: yaml
  label: Buoy Health Results API
  slug: buoy-health-results-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/buoy-health/openapi/buoy-health-results-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You will not use any manual or automated software, devices, or other processes (including but not limited to spiders, robots, scrapers, crawlers, avatars, data mining tools or the like) to "scrape" or download data from any web pages contained in our Services
  agent_onboarding:
    stance: prohibited
    text: create user accounts by automated means or under false or fraudulent pretenses.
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
    x-probed: https://www.buoyhealth.com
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
name: Buoy Health
provenance_date: '2026-11-09'
provider_name: Buoy Health
provider_slug: buoy-health
slug: buoy-health-ai-preferences
source_date: '2026-11-09'
source_filename: buoy-health-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.buoyhealth.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Buoy Health\naid: buoy-health\nurl: https://www.buoyhealth.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: create user accounts by automated means or under false or fraudulent pretenses.\nagent_actions:\n  stance: prohibited\n  text: You will not use any manual or automated software, devices, or other processes (including but not limited\n    to spiders, robots, scrapers, crawlers, avatars, data mining tools or the like) to \"scrape\"\
  \ or download data\n    from any web pages contained in our Services\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.buoyhealth.com\n"
source_yaml_url: https://artifacts.apis.io/buoy-health/ai-preferences/buoy-health-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
summary_line: 2 quoted statements, read from Buoy Health's own page on 2026-11-09.
synthetic: false
tags:
- Symptom Checker
- medical-triage
- Digital Health
- Healthcare
- Clinical AI
- Care Navigation
- Patient Engagement
- Diagnosis
- Telehealth
- OAuth
- Authentication
---
