---
api_specs:
- filename: defoorreport-com-news-api-openapi.yml
  format: yaml
  label: DeFoor Report News API
  slug: defoorreport-com-news-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/defoorreport-com/openapi/defoorreport-com-news-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: conditional
    text: 'When you connect an AI app, it can act for you only within the Report: read the news, save and remove your saved stories, follow topics and show your Just for you feed.'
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
    llms_txt_url: https://defoorreport.com/llms.txt
    x-probed: https://defoorreport.com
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
name: DeFoor Report
provenance_date: '2026-11-09'
provider_name: DeFoor Report
provider_slug: defoorreport-com
slug: defoorreport-com-ai-preferences
source_date: '2026-11-09'
source_filename: defoorreport-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://defoorreport.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: DeFoor Report\naid: defoorreport-com\nurl: https://defoorreport.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: 'When you connect an AI app, it can act for you only within the Report: read the news, save and remove your\n    saved stories, follow topics and show your Just for you feed.'\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals:\
  \ false\n  ai_txt_url: null\n  llms_txt_url: https://defoorreport.com/llms.txt\n  x-probed: https://defoorreport.com\n"
source_yaml_url: https://artifacts.apis.io/defoorreport-com/ai-preferences/defoorreport-com-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from DeFoor Report's own page on 2026-11-09.
synthetic: false
tags:
- Company
- News
- Artificial Intelligence
- Media
- News Aggregation
- MCP
- LLM
---
