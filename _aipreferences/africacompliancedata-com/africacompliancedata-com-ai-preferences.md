---
api_specs:
- filename: africacompliancedata-com-countries-api-openapi.yml
  format: yaml
  label: africacompliancedata-com Countries API
  slug: africacompliancedata-com-countries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/africacompliancedata-com/openapi/africacompliancedata-com-countries-api-openapi.yml
- filename: africacompliancedata-com-holidays-and-business-days-api-openapi.yml
  format: yaml
  label: africacompliancedata-com Holidays and business days API
  slug: africacompliancedata-com-holidays-and-business-days-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/africacompliancedata-com/openapi/africacompliancedata-com-holidays-and-business-days-api-openapi.yml
- filename: africacompliancedata-com-private-mode-api-openapi.yml
  format: yaml
  label: africacompliancedata-com Private mode API
  slug: africacompliancedata-com-private-mode-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/africacompliancedata-com/openapi/africacompliancedata-com-private-mode-api-openapi.yml
- filename: africacompliancedata-com-public-api-openapi.yml
  format: yaml
  label: africacompliancedata-com Public API
  slug: africacompliancedata-com-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/africacompliancedata-com/openapi/africacompliancedata-com-public-api-openapi.yml
- filename: africacompliancedata-com-tax-data-api-openapi.yml
  format: yaml
  label: africacompliancedata-com Tax data API
  slug: africacompliancedata-com-tax-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/africacompliancedata-com/openapi/africacompliancedata-com-tax-data-api-openapi.yml
- filename: africacompliancedata-com-webhooks-api-openapi.yml
  format: yaml
  label: africacompliancedata-com Webhooks API
  slug: africacompliancedata-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/africacompliancedata-com/openapi/africacompliancedata-com-webhooks-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: You are responsible for what your agents do with your key and with the data, as if you had done it yourself. Set them up so they stay within your plan's limits and these terms.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: You may connect the Service to AI assistants and agents through our MCP server or API, and use the answers as context for your own work or inside your product.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://africacompliancedata.com/llms.txt
    x-probed: https://africacompliancedata.com
  train_ai:
    stance: prohibited
    text: You must not use the data to train, fine-tune or evaluate an AI model
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: africacompliancedata-com
provenance_date: '2026-11-09'
provider_name: africacompliancedata-com
provider_slug: africacompliancedata-com
slug: africacompliancedata-com-ai-preferences
source_date: '2026-11-09'
source_filename: africacompliancedata-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://africacompliancedata.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: africacompliancedata-com\naid: africacompliancedata-com\nurl: https://africacompliancedata.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: You must not use the data to train, fine-tune or evaluate an AI model\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: You may connect the Service to AI assistants and agents through our MCP server or API, and use the answers\n    as context for your own work or inside your product.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: You are responsible for\
  \ what your agents do with your key and with the data, as if you had done it yourself.\n    Set them up so they stay within your plan's limits and these terms.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://africacompliancedata.com/llms.txt\n  x-probed: https://africacompliancedata.com\n"
source_yaml_url: https://artifacts.apis.io/africacompliancedata-com/ai-preferences/africacompliancedata-com-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from africacompliancedata-com's own page on 2026-11-09.
synthetic: false
tags:
- Africa
- Compliance
- Tax
- Holidays
- Data
---
