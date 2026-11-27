---
api_specs:
- filename: checkmate-health-api-openapi.yml
  format: yaml
  label: Checkmate Health API
  slug: checkmate-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/checkmate/openapi/checkmate-health-api-openapi.yml
- filename: checkmate-merchants-api-openapi.yml
  format: yaml
  label: Checkmate Merchants API
  slug: checkmate-merchants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/checkmate/openapi/checkmate-merchants-api-openapi.yml
- filename: checkmate-shoppers-api-openapi.yml
  format: yaml
  label: Checkmate Shoppers API
  slug: checkmate-shoppers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/checkmate/openapi/checkmate-shoppers-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: you will not access the Site through automated or non-human means, whether through a bot, script or otherwise
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: prohibited
    text: Use a buying agent or purchasing agent to make purchases on the Site, including through Checkmate Cash
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://joincheckmate.com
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
name: Checkmate
provenance_date: '2026-11-09'
provider_name: Checkmate
provider_slug: checkmate
slug: checkmate-ai-preferences
source_date: '2026-11-09'
source_filename: checkmate-ai-preferences.yml
source_heading: AI Preferences
source_page: https://joincheckmate.com/terms-conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Checkmate\naid: checkmate\nurl: https://joincheckmate.com/terms-conditions\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: you will not access the Site through automated or non-human means, whether through a bot, script or otherwise\nagent_purchases:\n  stance: prohibited\n  text: Use a buying agent or purchasing agent to make purchases on the Site, including through Checkmate\
  \ Cash\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://joincheckmate.com\n"
source_yaml_url: https://artifacts.apis.io/checkmate/ai-preferences/checkmate-ai-preferences.yml
stated_fields:
- agent_actions
- agent_purchases
summary_line: 2 quoted statements, read from Checkmate's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Consumer
- Commerce
- E-Commerce
- Shopping
- Discount Codes
- Coupons
- Merchants
- MCP
- Agentic Commerce
- Retail
---
