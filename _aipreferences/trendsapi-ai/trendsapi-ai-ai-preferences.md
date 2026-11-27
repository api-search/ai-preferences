---
api_specs:
- filename: trendsapi-ai-trends-api-openapi.yml
  format: yaml
  label: trendsapi-ai Trends API
  slug: trendsapi-ai-trends-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trendsapi-ai/openapi/trendsapi-ai-trends-api-openapi.yml
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: conditional
    text: scrape, harvest, or otherwise extract data from the Service through automated means other than the API within its documented quotas
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: use through an AI assistant or MCP client that you control.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://trendsapi.ai/llms.txt
    x-probed: https://trendsapi.ai
  train_ai:
    stance: prohibited
    text: use Output to build, train, fine-tune, or improve any machine-learning model, large language model, search index, or competing trend or analytics product without our prior written consent
  train_genai:
    stance: prohibited
    text: use Output to build, train, fine-tune, or improve any machine-learning model, large language model, search index, or competing trend or analytics product without our prior written consent
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: trendsapi-ai
provenance_date: '2026-11-10'
provider_name: trendsapi-ai
provider_slug: trendsapi-ai
slug: trendsapi-ai-ai-preferences
source_date: '2026-11-10'
source_filename: trendsapi-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://trendsapi.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: trendsapi-ai\naid: trendsapi-ai\nurl: https://trendsapi.ai/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: use Output to build, train, fine-tune, or improve any machine-learning model, large language model, search\n    index, or competing trend or analytics product without our prior written consent\ntrain_genai:\n  stance: prohibited\n  text: use Output to build, train, fine-tune, or improve any machine-learning model, large language model, search\n    index, or competing trend or analytics product without our prior written consent\nai_use:\n  stance: allowed\n  text: use through\
  \ an AI assistant or MCP client that you control.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: scrape, harvest, or otherwise extract data from the Service through automated means other than the API within\n    its documented quotas\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://trendsapi.ai/llms.txt\n  x-probed: https://trendsapi.ai\n"
source_yaml_url: https://artifacts.apis.io/trendsapi-ai/ai-preferences/trendsapi-ai-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
- agent_actions
summary_line: 4 quoted statements, read from trendsapi-ai's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Data
- Trends
- Analytics
- Marketing
---
