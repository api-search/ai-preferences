---
api_specs:
- filename: holidays-countries-api-openapi.yml
  format: yaml
  label: Holiday API Countries API
  slug: holidays-countries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/holidays/openapi/holidays-countries-api-openapi.yml
- filename: holidays-holidays-api-openapi.yml
  format: yaml
  label: Holiday API Holidays API
  slug: holidays-holidays-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/holidays/openapi/holidays-holidays-api-openapi.yml
- filename: holidays-languages-api-openapi.yml
  format: yaml
  label: Holiday API Languages API
  slug: holidays-languages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/holidays/openapi/holidays-languages-api-openapi.yml
- filename: holidays-workdays-api-openapi.yml
  format: yaml
  label: Holiday API Workdays API
  slug: holidays-workdays-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/holidays/openapi/holidays-workdays-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: to spam, phish, pharm, pretext, spider, crawl, or scrape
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
    x-probed: https://holidayapi.com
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
name: Holiday API
provenance_date: '2026-11-09'
provider_name: Holiday API
provider_slug: holidays
slug: holidays-ai-preferences
source_date: '2026-11-09'
source_filename: holidays-ai-preferences.yml
source_heading: AI Preferences
source_page: https://holidayapi.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Holiday API\naid: holidays\nurl: https://holidayapi.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: to spam, phish, pharm, pretext, spider, crawl, or scrape\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://holidayapi.com\n"
source_yaml_url: https://artifacts.apis.io/holidays/ai-preferences/holidays-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Holiday API's own page on 2026-11-09.
synthetic: false
tags:
- Calendar
- Holidays
- Public Holidays
- Observances
- Reference Data
- Countries
- Language
- Workdays
- Business Days
- Localization
---
