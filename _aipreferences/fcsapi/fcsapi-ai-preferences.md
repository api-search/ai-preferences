---
api_specs:
- filename: fcsapi-forex-api-openapi.yml
  format: yaml
  label: FCS API Forex API
  slug: fcsapi-forex-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fcsapi/openapi/fcsapi-forex-api-openapi.yml
- filename: fcsapi-raw-api-openapi.yml
  format: yaml
  label: FCS API Raw API
  slug: fcsapi-raw-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fcsapi/openapi/fcsapi-raw-api-openapi.yml
- filename: fcsapi-stock-api-openapi.yml
  format: yaml
  label: FCS API Stock API
  slug: fcsapi-stock-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fcsapi/openapi/fcsapi-stock-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: you'll not use any robo or automatic mechanism, including without limitation, any currency exchange data, from the web Site.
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
    ai_txt_url: https://fcsapi.com/ai.txt
    aipref_header: false
    content_signals: false
    llms_txt_url: https://fcsapi.com/llms.txt
    x-probed: https://fcsapi.com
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
name: FCS API
provenance_date: '2026-11-09'
provider_name: FCS API
provider_slug: fcsapi
slug: fcsapi-ai-preferences
source_date: '2026-11-09'
source_filename: fcsapi-ai-preferences.yml
source_heading: AI Preferences
source_page: https://fcsapi.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: FCS API\naid: fcsapi\nurl: https://fcsapi.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: you'll not use any robo or automatic mechanism, including without limitation, any currency exchange data,\n    from the web Site.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: https://fcsapi.com/ai.txt\n  llms_txt_url:\
  \ https://fcsapi.com/llms.txt\n  x-probed: https://fcsapi.com\n"
source_yaml_url: https://artifacts.apis.io/fcsapi/ai-preferences/fcsapi-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from FCS API's own page on 2026-11-09.
synthetic: false
tags:
- Finance
- Foreign Exchange
- Cryptocurrency
- Stocks
- Data API
---
