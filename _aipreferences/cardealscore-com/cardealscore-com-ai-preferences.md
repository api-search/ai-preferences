---
api_specs:
- filename: cardealscore-com-explain-api-openapi.yml
  format: yaml
  label: DealScore Explain API
  slug: cardealscore-com-explain-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cardealscore-com/openapi/cardealscore-com-explain-api-openapi.yml
- filename: cardealscore-com-health-api-openapi.yml
  format: yaml
  label: DealScore Health API
  slug: cardealscore-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cardealscore-com/openapi/cardealscore-com-health-api-openapi.yml
- filename: cardealscore-com-quote-check-api-openapi.yml
  format: yaml
  label: DealScore Quote Check API
  slug: cardealscore-com-quote-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cardealscore-com/openapi/cardealscore-com-quote-check-api-openapi.yml
- filename: cardealscore-com-score-api-openapi.yml
  format: yaml
  label: DealScore Score API
  slug: cardealscore-com-score-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cardealscore-com/openapi/cardealscore-com-score-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: allowed
    text: Agents call it from MCP ( score_deal ) or REST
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
    llms_txt_url: https://cardealscore.com/llms.txt
    x-probed: https://cardealscore.com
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
name: DealScore
provenance_date: '2026-11-09'
provider_name: DealScore
provider_slug: cardealscore-com
slug: cardealscore-com-ai-preferences
source_date: '2026-11-09'
source_filename: cardealscore-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://cardealscore.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: DealScore\naid: cardealscore-com\nurl: https://cardealscore.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: allowed\n  text: Agents call it from MCP ( score_deal ) or REST\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://cardealscore.com/llms.txt\n  x-probed: https://cardealscore.com\n"
source_yaml_url: https://artifacts.apis.io/cardealscore-com/ai-preferences/cardealscore-com-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from DealScore's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Used Car
- Artificial Intelligence
- Pricing
- MCP
---
