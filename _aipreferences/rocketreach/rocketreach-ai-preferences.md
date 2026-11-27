---
api_specs:
- filename: rocketreach-account-api-openapi.yml
  format: yaml
  label: RocketReach Account API
  slug: rocketreach-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rocketreach/openapi/rocketreach-account-api-openapi.yml
- filename: rocketreach-company-data-api-api-openapi.yml
  format: yaml
  label: RocketReach Company Data API
  slug: rocketreach-company-data-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rocketreach/openapi/rocketreach-company-data-api-api-openapi.yml
- filename: rocketreach-people-data-api-api-openapi.yml
  format: yaml
  label: RocketReach People Data API
  slug: rocketreach-people-data-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rocketreach/openapi/rocketreach-people-data-api-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You may not launch any automated system or script, including without limitation, “ robots ,” “ spiders ,” or “ offline readers ,” that automates extraction of content or Lookup Information from the Services.
  agent_onboarding:
    stance: prohibited
    text: Accounts registered by “ bots ” or other automated methods are not permitted.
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
    x-probed: https://rocketreach.co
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
name: RocketReach
provenance_date: '2026-11-10'
provider_name: RocketReach
provider_slug: rocketreach
slug: rocketreach-ai-preferences
source_date: '2026-11-10'
source_filename: rocketreach-ai-preferences.yml
source_heading: AI Preferences
source_page: https://rocketreach.co/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: RocketReach\naid: rocketreach\nurl: https://rocketreach.co/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: Accounts registered by “ bots ” or other automated methods are not permitted.\nagent_actions:\n  stance: prohibited\n  text: You may not launch any automated system or script, including without limitation, “ robots ,” “ spiders ,”\n    or “ offline readers ,” that automates extraction of content or Lookup Information from the Services.\n\
  agent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://rocketreach.co\n"
source_yaml_url: https://artifacts.apis.io/rocketreach/ai-preferences/rocketreach-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
summary_line: 2 quoted statements, read from RocketReach's own page on 2026-11-10.
synthetic: false
tags:
- B2B
- Contact Data
- Email Lookup
- Phone Lookup
- Sales Intelligence
- Lead Generation
- People Search
- Company Search
- Data Enrichment
- Prospecting
- Recruiting
- Webhook
---
