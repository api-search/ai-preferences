---
api_specs:
- filename: airportloungelist-com-access-api-openapi.yml
  format: yaml
  label: Airport Lounge List Access API
  slug: airportloungelist-com-access-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airportloungelist-com/openapi/airportloungelist-com-access-api-openapi.yml
- filename: airportloungelist-com-airports-api-openapi.yml
  format: yaml
  label: Airport Lounge List Airports API
  slug: airportloungelist-com-airports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airportloungelist-com/openapi/airportloungelist-com-airports-api-openapi.yml
- filename: airportloungelist-com-lounges-api-openapi.yml
  format: yaml
  label: Airport Lounge List Lounges API
  slug: airportloungelist-com-lounges-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airportloungelist-com/openapi/airportloungelist-com-lounges-api-openapi.yml
- filename: airportloungelist-com-networks-api-openapi.yml
  format: yaml
  label: Airport Lounge List Networks API
  slug: airportloungelist-com-networks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airportloungelist-com/openapi/airportloungelist-com-networks-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: All MCP tools require you to authorize the client through OAuth 2.0.
  agent_onboarding:
    stance: conditional
    text: The MCP server needs an account.
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: You can use the Service through the website, the mobile app, or an AI assistant connected to our MCP server.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: https://airportloungelist.com/llms.txt
    x-probed: https://airportloungelist.com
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
name: Airport Lounge List
provenance_date: '2026-11-09'
provider_name: Airport Lounge List
provider_slug: airportloungelist-com
slug: airportloungelist-com-ai-preferences
source_date: '2026-11-09'
source_filename: airportloungelist-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://airportloungelist.com/legal/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Airport Lounge List\naid: airportloungelist-com\nurl: https://airportloungelist.com/legal/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: You can use the Service through the website, the mobile app, or an AI assistant connected to our MCP server.\nagent_onboarding:\n  stance: conditional\n  text: The MCP server needs an account.\nagent_actions:\n  stance: conditional\n  text: All MCP tools require you to authorize the client through OAuth 2.0.\nagent_purchases:\n  stance: unstated\n  text: null\n\
  signals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://airportloungelist.com/llms.txt\n  x-probed: https://airportloungelist.com\n"
source_yaml_url: https://artifacts.apis.io/airportloungelist-com/ai-preferences/airportloungelist-com-ai-preferences.yml
stated_fields:
- ai_use
- agent_onboarding
- agent_actions
summary_line: 3 quoted statements, read from Airport Lounge List's own page on 2026-11-09.
synthetic: false
tags:
- Airport
- Travel
- Lounge
- Aviation
- Comparison
- Company
---
