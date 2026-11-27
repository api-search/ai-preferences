---
api_specs:
- filename: finzdata-com-finzdata-api-openapi.yml
  format: yaml
  label: FinzData API
  slug: finzdata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finzdata-com/openapi/finzdata-com-finzdata-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: conditional
    text: access the service other than through the API, the client and the website.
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
    content_signals: true
    llms_txt_url: https://finzdata.com/llms.txt
    x-probed: https://finzdata.com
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
name: FinzData
provenance_date: '2026-11-09'
provider_name: FinzData
provider_slug: finzdata-com
slug: finzdata-com-ai-preferences
source_date: '2026-11-09'
source_filename: finzdata-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://finzdata.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: FinzData\naid: finzdata-com\nurl: https://finzdata.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: access the service other than through the API, the client and the website.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://finzdata.com/llms.txt\n  x-probed: https://finzdata.com\n"
source_yaml_url: https://artifacts.apis.io/finzdata-com/ai-preferences/finzdata-com-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from FinzData's own page on 2026-11-09.
synthetic: false
tags:
- Finance
- Market Data
- Historical Data
- Python
---
