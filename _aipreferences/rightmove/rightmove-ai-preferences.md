---
api_specs:
- filename: rightmove-property-api-openapi.yml
  format: yaml
  label: Rightmove Property API
  slug: rightmove-property-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rightmove/openapi/rightmove-property-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Rightmove prohibits the scraping of its content.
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
    x-probed: https://www.rightmove.co.uk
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
name: Rightmove
provenance_date: '2026-11-10'
provider_name: Rightmove
provider_slug: rightmove
slug: rightmove-ai-preferences
source_date: '2026-11-10'
source_filename: rightmove-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.rightmove.co.uk/c/terms-of-use/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Rightmove\naid: rightmove\nurl: https://www.rightmove.co.uk/c/terms-of-use/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  sources:\n  - https://api-docs.rightmove.co.uk/terms\n  - https://www.rightmove.co.uk/c/terms-of-use/\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Rightmove prohibits the scraping of its content.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url:\
  \ null\n  llms_txt_url: null\n  x-probed: https://www.rightmove.co.uk\n"
source_yaml_url: https://artifacts.apis.io/rightmove/ai-preferences/rightmove-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Rightmove's own page on 2026-11-10.
synthetic: false
tags:
- Real Estate
- United Kingdom
- Property Listings
- Property Portal
- PropTech
- Rentals
- Commercial Real Estate
- Data Feed
---
