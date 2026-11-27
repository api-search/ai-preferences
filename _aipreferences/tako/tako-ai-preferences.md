---
api_specs:
- filename: tako-agent-api-openapi.yml
  format: yaml
  label: Tako Agent API
  slug: tako-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tako/openapi/tako-agent-api-openapi.yml
- filename: tako-tako-api-openapi.yml
  format: yaml
  label: Tako API
  slug: tako-tako-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tako/openapi/tako-tako-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: (d) use any robots, scraping, or similar data-gathering methods
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: You must clearly attribute the underlying data sources identified by Tako whenever displaying, distributing, or otherwise using Content, including in any outputs derived from Content
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: https://tako.com/llms.txt
    x-probed: https://www.tako.com
  train_ai:
    stance: prohibited
    text: (v) use Content to train, fine-tune, distill, develop, or improve any machine-learning or artificial-intelligence model or system.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Tako
provenance_date: '2026-11-10'
provider_name: Tako
provider_slug: tako
slug: tako-ai-preferences
source_date: '2026-11-10'
source_filename: tako-ai-preferences.yml
source_heading: AI Preferences
source_page: https://tako.com/tos/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Tako\naid: tako\nurl: https://tako.com/tos/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: (v) use Content to train, fine-tune, distill, develop, or improve any machine-learning or artificial-intelligence\n    model or system.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: You must clearly attribute the underlying data sources identified by Tako whenever displaying, distributing,\n    or otherwise using Content, including in any outputs derived from Content\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n\
  \  text: (d) use any robots, scraping, or similar data-gathering methods\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://tako.com/llms.txt\n  x-probed: https://www.tako.com\n"
source_yaml_url: https://artifacts.apis.io/tako/ai-preferences/tako-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Tako's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Data
- Search
- Answer Engine
- Financial Data
- Knowledge Graph
- Agents
- MCP
- Data Visualization
---
