---
api_specs:
- filename: citedtravel-com-billing-api-openapi.yml
  format: yaml
  label: CitedTravel Billing API
  slug: citedtravel-com-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/citedtravel-com/openapi/citedtravel-com-billing-api-openapi.yml
- filename: citedtravel-com-entry-api-openapi.yml
  format: yaml
  label: CitedTravel Entry API
  slug: citedtravel-com-entry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/citedtravel-com/openapi/citedtravel-com-entry-api-openapi.yml
- filename: citedtravel-com-facts-api-openapi.yml
  format: yaml
  label: CitedTravel Facts API
  slug: citedtravel-com-facts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/citedtravel-com/openapi/citedtravel-com-facts-api-openapi.yml
- filename: citedtravel-com-meta-api-openapi.yml
  format: yaml
  label: CitedTravel Meta API
  slug: citedtravel-com-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/citedtravel-com/openapi/citedtravel-com-meta-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: allowed
    text: You may call the Service from AI agents and other automated systems.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: conditional
    text: You are responsible for what your agents do with your key or wallet, including the requests and payments they make; set spending and rate limits on your side.
  ai_use:
    stance: allowed
    text: use, cache and display API outputs in your own products and agents
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://citedtravel.com/llms.txt
    x-probed: https://citedtravel.com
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
name: CitedTravel
provenance_date: '2026-11-09'
provider_name: CitedTravel
provider_slug: citedtravel-com
slug: citedtravel-com-ai-preferences
source_date: '2026-11-09'
source_filename: citedtravel-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://citedtravel.com/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: CitedTravel\naid: citedtravel-com\nurl: https://citedtravel.com/terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: use, cache and display API outputs in your own products and agents\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: allowed\n  text: You may call the Service from AI agents and other automated systems.\nagent_purchases:\n  stance: conditional\n  text: You are responsible for what your agents do with your key or wallet, including the requests and payments\n\
  \    they make; set spending and rate limits on your side.\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://citedtravel.com/llms.txt\n  x-probed: https://citedtravel.com\n"
source_yaml_url: https://artifacts.apis.io/citedtravel-com/ai-preferences/citedtravel-com-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
- agent_purchases
summary_line: 3 quoted statements, read from CitedTravel's own page on 2026-11-09.
synthetic: false
tags:
- Travel
- Data
- Travel Facts
- Open Data
---
