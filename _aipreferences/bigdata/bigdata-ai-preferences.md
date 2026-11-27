---
api_specs:
- filename: bigdata-analyst-estimates-api-openapi.yml
  format: yaml
  label: RavenPack Analyst Estimates API
  slug: bigdata-analyst-estimates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bigdata/openapi/bigdata-analyst-estimates-api-openapi.yml
- filename: bigdata-company-events-api-openapi.yml
  format: yaml
  label: RavenPack Company & Events API
  slug: bigdata-company-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bigdata/openapi/bigdata-company-events-api-openapi.yml
- filename: bigdata-financials-ratios-api-openapi.yml
  format: yaml
  label: RavenPack Financials & Ratios API
  slug: bigdata-financials-ratios-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bigdata/openapi/bigdata-financials-ratios-api-openapi.yml
- filename: bigdata-fixed-income-api-openapi.yml
  format: yaml
  label: RavenPack Fixed Income API
  slug: bigdata-fixed-income-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bigdata/openapi/bigdata-fixed-income-api-openapi.yml
- filename: bigdata-fund-holdings-api-openapi.yml
  format: yaml
  label: RavenPack Fund Holdings API
  slug: bigdata-fund-holdings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bigdata/openapi/bigdata-fund-holdings-api-openapi.yml
- filename: bigdata-market-data-api-openapi.yml
  format: yaml
  label: RavenPack Market Data API
  slug: bigdata-market-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bigdata/openapi/bigdata-market-data-api-openapi.yml
- filename: bigdata-private-markets-api-openapi.yml
  format: yaml
  label: RavenPack Private Markets API
  slug: bigdata-private-markets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bigdata/openapi/bigdata-private-markets-api-openapi.yml
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: systematically download, scrape, harvest, or extract Bigdata Content, whether via the Chatbot, the website, the API, or a Connected Model
  agent_onboarding:
    stance: conditional
    text: Before connecting a Connected Model to Bigdata.com via MCP, you must register it under your account
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: Bigdata Content may only be consumed through Chatbot sessions or Connected Models operating under Zero Data Retention
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://bigdata.com/llms.txt
    x-probed: https://bigdata.com
  train_ai:
    stance: prohibited
    text: use the Services or Bigdata Content to create, train, fine-tune, evaluate, or improve any new or existing AI, machine-learning, or software model that you or third parties might offer, except by written confirmation from us
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: RavenPack
provenance_date: '2026-11-09'
provider_name: RavenPack
provider_slug: bigdata
slug: bigdata-ai-preferences
source_date: '2026-11-09'
source_filename: bigdata-ai-preferences.yml
source_heading: AI Preferences
source_page: https://bigdata.com/terms-and-conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: RavenPack\naid: bigdata\nurl: https://bigdata.com/terms-and-conditions\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: use the Services or Bigdata Content to create, train, fine-tune, evaluate, or improve any new or existing\n    AI, machine-learning, or software model that you or third parties might offer, except by written confirmation\n    from us\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: Bigdata Content may only be consumed through Chatbot sessions or Connected Models operating under Zero Data\n    Retention\nagent_onboarding:\n  stance:\
  \ conditional\n  text: Before connecting a Connected Model to Bigdata.com via MCP, you must register it under your account\nagent_actions:\n  stance: prohibited\n  text: systematically download, scrape, harvest, or extract Bigdata Content, whether via the Chatbot, the website,\n    the API, or a Connected Model\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://bigdata.com/llms.txt\n  x-probed: https://bigdata.com\n"
source_yaml_url: https://artifacts.apis.io/bigdata/ai-preferences/bigdata-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_onboarding
- agent_actions
summary_line: 4 quoted statements, read from RavenPack's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Finance
- Artificial Intelligence
- Data Analytics
- Market Insights
---
