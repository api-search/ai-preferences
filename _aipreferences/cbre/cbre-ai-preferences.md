---
api_specs:
- filename: cbre-real-estate-api-openapi.yml
  format: yaml
  label: CBRE Real Estate API
  slug: cbre-real-estate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cbre/openapi/cbre-real-estate-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: spidering, screen scraping, database scraping, or any other activity with the purpose of obtaining lists of users or any other information, including specifically, property listings available through the site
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
    llms_txt_url: https://www.cbre.com/llms.txt
    x-probed: https://www.cbre.com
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
name: CBRE
provenance_date: '2026-11-09'
provider_name: CBRE
provider_slug: cbre
slug: cbre-ai-preferences
source_date: '2026-11-09'
source_filename: cbre-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.cbre.com/about-us/disclaimer-terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: CBRE\naid: cbre\nurl: https://www.cbre.com/about-us/disclaimer-terms-of-use\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: spidering, screen scraping, database scraping, or any other activity with the purpose of obtaining lists\n    of users or any other information, including specifically, property listings available through the site\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n\
  \  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.cbre.com/llms.txt\n  x-probed: https://www.cbre.com\n"
source_yaml_url: https://artifacts.apis.io/cbre/ai-preferences/cbre-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from CBRE's own page on 2026-11-09.
synthetic: false
tags:
- Analytics
- Commercial Real Estate
- Facilities Management
- Fortune 500
- Investment Management
- Property Management
- Real Estate
- Valuation
---
