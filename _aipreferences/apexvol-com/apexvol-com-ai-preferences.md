---
api_specs:
- filename: apexvol-com-account-and-index-api-openapi.yml
  format: yaml
  label: ApexVol Account and index API
  slug: apexvol-com-account-and-index-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apexvol-com/openapi/apexvol-com-account-and-index-api-openapi.yml
- filename: apexvol-com-earnings-and-expected-move-api-openapi.yml
  format: yaml
  label: ApexVol Earnings and expected move API
  slug: apexvol-com-earnings-and-expected-move-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apexvol-com/openapi/apexvol-com-earnings-and-expected-move-api-openapi.yml
- filename: apexvol-com-events-and-calendars-api-openapi.yml
  format: yaml
  label: ApexVol Events and calendars API
  slug: apexvol-com-events-and-calendars-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apexvol-com/openapi/apexvol-com-events-and-calendars-api-openapi.yml
- filename: apexvol-com-gamma-exposure-api-openapi.yml
  format: yaml
  label: ApexVol Gamma exposure API
  slug: apexvol-com-gamma-exposure-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apexvol-com/openapi/apexvol-com-gamma-exposure-api-openapi.yml
- filename: apexvol-com-implied-volatility-api-openapi.yml
  format: yaml
  label: ApexVol Implied volatility API
  slug: apexvol-com-implied-volatility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apexvol-com/openapi/apexvol-com-implied-volatility-api-openapi.yml
- filename: apexvol-com-options-chain-api-openapi.yml
  format: yaml
  label: ApexVol Options chain API
  slug: apexvol-com-options-chain-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apexvol-com/openapi/apexvol-com-options-chain-api-openapi.yml
- filename: apexvol-com-options-flow-api-openapi.yml
  format: yaml
  label: ApexVol Options flow API
  slug: apexvol-com-options-flow-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apexvol-com/openapi/apexvol-com-options-flow-api-openapi.yml
- filename: apexvol-com-options-greeks-api-openapi.yml
  format: yaml
  label: ApexVol Options Greeks API
  slug: apexvol-com-options-greeks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apexvol-com/openapi/apexvol-com-options-greeks-api-openapi.yml
- filename: apexvol-com-portfolio-risk-api-openapi.yml
  format: yaml
  label: ApexVol Portfolio risk API
  slug: apexvol-com-portfolio-risk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apexvol-com/openapi/apexvol-com-portfolio-risk-api-openapi.yml
- filename: apexvol-com-screeners-api-openapi.yml
  format: yaml
  label: ApexVol Screeners API
  slug: apexvol-com-screeners-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apexvol-com/openapi/apexvol-com-screeners-api-openapi.yml
- filename: apexvol-com-stock-analytics-api-openapi.yml
  format: yaml
  label: ApexVol Stock analytics API
  slug: apexvol-com-stock-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apexvol-com/openapi/apexvol-com-stock-analytics-api-openapi.yml
- filename: apexvol-com-strategies-api-openapi.yml
  format: yaml
  label: ApexVol Strategies API
  slug: apexvol-com-strategies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apexvol-com/openapi/apexvol-com-strategies-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: conditional
    text: use any automated means (e.g., bots, spiders, scrapers) to access the Services in a manner that may impair their operation or circumvent usage limits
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
    llms_txt_url: https://apexvol.com/llms.txt
    x-probed: https://apexvol.com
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
name: ApexVol
provenance_date: '2026-11-09'
provider_name: ApexVol
provider_slug: apexvol-com
slug: apexvol-com-ai-preferences
source_date: '2026-11-09'
source_filename: apexvol-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://apexvol.com/terms_and_conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: ApexVol\naid: apexvol-com\nurl: https://apexvol.com/terms_and_conditions\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: use any automated means (e.g., bots, spiders, scrapers) to access the Services in a manner that may impair\n    their operation or circumvent usage limits\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url:\
  \ null\n  llms_txt_url: https://apexvol.com/llms.txt\n  x-probed: https://apexvol.com\n"
source_yaml_url: https://artifacts.apis.io/apexvol-com/ai-preferences/apexvol-com-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from ApexVol's own page on 2026-11-09.
synthetic: false
tags:
- Options
- Analytics
- Trading
- Finance
- Terminal
---
