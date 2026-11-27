---
api_specs:
- filename: stockgro-health-api-openapi.yml
  format: yaml
  label: StockGro Health API
  slug: stockgro-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stockgro/openapi/stockgro-health-api-openapi.yml
- filename: stockgro-process-api-openapi.yml
  format: yaml
  label: StockGro Process API
  slug: stockgro-process-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stockgro/openapi/stockgro-process-api-openapi.yml
- filename: stockgro-tradeview-intraday-model-api-api-openapi.yml
  format: yaml
  label: StockGro TradeView Intraday Model API
  slug: stockgro-tradeview-intraday-model-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stockgro/openapi/stockgro-tradeview-intraday-model-api-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You agree not to use any automated means, including, without limitation, agents, robots, scripts, or spiders, to access, monitor, or copy any part of our sites;
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: unstated
    text: This tool utilizes Artificial Intelligence (AI) algorithms to generate research outputs and provide financial insights.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.stockgro.club/llms.txt
    x-probed: https://www.stockgro.club
  train_ai:
    stance: prohibited
    text: use it to construct, validate or operate any index, model, algorithm, product or service
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: StockGro
provenance_date: '2026-11-10'
provider_name: StockGro
provider_slug: stockgro
slug: stockgro-ai-preferences
source_date: '2026-11-10'
source_filename: stockgro-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.stockgro.club/tandc/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: StockGro\naid: stockgro\nurl: https://www.stockgro.club/tandc/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: prohibited\n  text: use it to construct, validate or operate any index, model, algorithm, product or service\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: This tool utilizes Artificial Intelligence (AI) algorithms to generate research outputs and provide financial\n    insights.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: You agree not to use any automated means, including, without limitation,\
  \ agents, robots, scripts, or spiders,\n    to access, monitor, or copy any part of our sites;\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.stockgro.club/llms.txt\n  x-probed: https://www.stockgro.club\n"
source_yaml_url: https://artifacts.apis.io/stockgro/ai-preferences/stockgro-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from StockGro's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Financial Services
- Stock Market
- Investing
- Market Data
- Financial Education
- Fintech
- India
- Advisory
- Social Investing
---
