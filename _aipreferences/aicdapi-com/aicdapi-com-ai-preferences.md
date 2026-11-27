---
api_specs:
- filename: aicdapi-com-agenda-hits-api-openapi.yml
  format: yaml
  label: aicdapi-com Agenda hits API
  slug: aicdapi-com-agenda-hits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aicdapi-com/openapi/aicdapi-com-agenda-hits-api-openapi.yml
- filename: aicdapi-com-customer-civic-data-api-openapi.yml
  format: yaml
  label: aicdapi-com Customer civic data API
  slug: aicdapi-com-customer-civic-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aicdapi-com/openapi/aicdapi-com-customer-civic-data-api-openapi.yml
- filename: aicdapi-com-data-reports-api-openapi.yml
  format: yaml
  label: aicdapi-com Data reports API
  slug: aicdapi-com-data-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aicdapi-com/openapi/aicdapi-com-data-reports-api-openapi.yml
- filename: aicdapi-com-mcp-api-openapi.yml
  format: yaml
  label: aicdapi-com MCP API
  slug: aicdapi-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aicdapi-com/openapi/aicdapi-com-mcp-api-openapi.yml
- filename: aicdapi-com-public-api-specification-api-openapi.yml
  format: yaml
  label: aicdapi-com Public API specification API
  slug: aicdapi-com-public-api-specification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aicdapi-com/openapi/aicdapi-com-public-api-specification-api-openapi.yml
- filename: aicdapi-com-research-coverage-api-openapi.yml
  format: yaml
  label: aicdapi-com Research coverage API
  slug: aicdapi-com-research-coverage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aicdapi-com/openapi/aicdapi-com-research-coverage-api-openapi.yml
- filename: aicdapi-com-sources-api-openapi.yml
  format: yaml
  label: aicdapi-com Sources API
  slug: aicdapi-com-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aicdapi-com/openapi/aicdapi-com-sources-api-openapi.yml
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: conditional
    text: This is express permission for that automated access, processing, aggregation, and display notwithstanding general restrictions on bots, scripts, data collection, or commercial use elsewhere in these terms.
  agent_onboarding:
    stance: prohibited
    text: creating user accounts by automated means or under false pretenses
  agent_purchases:
    stance: conditional
    text: Review and authorize the price and payment requirements returned for the request.
  ai_use:
    stance: conditional
    text: You may access documented endpoints through your own software and authorized AI agents, and use lawfully obtained results in research, business applications, and customer-facing products within your paid entitlement and documented limits.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://aicdapi.com/llms.txt
    x-probed: https://aicdapi.com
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
name: aicdapi-com
provenance_date: '2026-11-09'
provider_name: aicdapi-com
provider_slug: aicdapi-com
slug: aicdapi-com-ai-preferences
source_date: '2026-11-09'
source_filename: aicdapi-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://aicdapi.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: aicdapi-com\naid: aicdapi-com\nurl: https://aicdapi.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: You may access documented endpoints through your own software and authorized AI agents, and use lawfully\n    obtained results in research, business applications, and customer-facing products within your paid entitlement\n    and documented limits.\nagent_onboarding:\n  stance: prohibited\n  text: creating user accounts by automated means or under false pretenses\nagent_actions:\n  stance:\
  \ conditional\n  text: This is express permission for that automated access, processing, aggregation, and display notwithstanding\n    general restrictions on bots, scripts, data collection, or commercial use elsewhere in these terms.\nagent_purchases:\n  stance: conditional\n  text: Review and authorize the price and payment requirements returned for the request.\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://aicdapi.com/llms.txt\n  x-probed: https://aicdapi.com\n"
source_yaml_url: https://artifacts.apis.io/aicdapi-com/ai-preferences/aicdapi-com-ai-preferences.yml
stated_fields:
- ai_use
- agent_onboarding
- agent_actions
- agent_purchases
summary_line: 4 quoted statements, read from aicdapi-com's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Civic Data
- Government
- MCP
---
