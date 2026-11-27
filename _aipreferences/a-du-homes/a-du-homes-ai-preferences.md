---
api_specs:
- filename: openapi.json
  format: json
  label: A-du API
  slug: a-du-api
  spec_type: OpenAPI
  url: https://a-du.homes/openapi.json
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Scrape, harvest, or use automated means to collect Listing locations or Member information
  agent_onboarding:
    stance: prohibited
    text: Use automated tools to create accounts or harvest account information
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: https://a-du.homes/ai.txt
    aipref_header: false
    content_signals: false
    llms_txt_url: https://a-du.homes/llms.txt
    x-probed: https://a-du.homes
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
name: A-du, LLC
provenance_date: '2026-11-09'
provider_name: A-du, LLC
provider_slug: a-du-homes
slug: a-du-homes-ai-preferences
source_date: '2026-11-09'
source_filename: a-du-homes-ai-preferences.yml
source_heading: AI Preferences
source_page: https://a-du.homes/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: A-du, LLC\naid: a-du-homes\nurl: https://a-du.homes/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: Use automated tools to create accounts or harvest account information\nagent_actions:\n  stance: prohibited\n  text: Scrape, harvest, or use automated means to collect Listing locations or Member information\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n \
  \ ai_txt_url: https://a-du.homes/ai.txt\n  llms_txt_url: https://a-du.homes/llms.txt\n  x-probed: https://a-du.homes\n"
source_yaml_url: https://artifacts.apis.io/a-du-homes/ai-preferences/a-du-homes-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
summary_line: 2 quoted statements, read from A-du, LLC's own page on 2026-11-09.
synthetic: false
tags:
- Real Estate
- Property Management
- ADU
- Rentals
- Construction
---
