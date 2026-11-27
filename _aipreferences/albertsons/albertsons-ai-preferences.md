---
api_specs:
- filename: albertsons-audiences-api-openapi.yml
  format: yaml
  label: albertsons Audiences API
  slug: albertsons-audiences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/albertsons/openapi/albertsons-audiences-api-openapi.yml
- filename: albertsons-campaigns-api-openapi.yml
  format: yaml
  label: albertsons Campaigns API
  slug: albertsons-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/albertsons/openapi/albertsons-campaigns-api-openapi.yml
- filename: albertsons-performance-api-openapi.yml
  format: yaml
  label: albertsons Performance API
  slug: albertsons-performance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/albertsons/openapi/albertsons-performance-api-openapi.yml
- filename: albertsons-reporting-api-openapi.yml
  format: yaml
  label: albertsons Reporting API
  slug: albertsons-reporting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/albertsons/openapi/albertsons-reporting-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You agree not to use or launch any automated system, including without limitation, "robots," "spiders," "crawlers,"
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
    x-probed: https://www.albertsons.com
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
name: Albertsons
provenance_date: '2026-11-09'
provider_name: Albertsons
provider_slug: albertsons
slug: albertsons-ai-preferences
source_date: '2026-11-09'
source_filename: albertsons-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.albertsons.com/terms-of-use.html
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Albertsons\naid: albertsons\nurl: https://www.albertsons.com/terms-of-use.html\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: You agree not to use or launch any automated system, including without limitation, \"robots,\" \"spiders,\"\n    \"crawlers,\"\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url:\
  \ null\n  x-probed: https://www.albertsons.com\n"
source_yaml_url: https://artifacts.apis.io/albertsons/ai-preferences/albertsons-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Albertsons's own page on 2026-11-09.
synthetic: false
tags:
- Grocery
- Retail
- Retail Media
- Advertising
- Campaigns
- Analytics
- Consumer Goods
- Food
- Pharmacy
---
