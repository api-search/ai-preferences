---
api_specs:
- filename: eloedge-com-openapi-generated.yml
  format: yaml
  label: eloedge-com API
  slug: eloedge-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eloedge-com/openapi/_ae-authored/eloedge-com-openapi-generated.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: 'The Service is built so software, including AI agents, can read our data and act on it without a person in the loop. If you connect software to the Service: You are responsible for everything it does'
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: You can use our data for your own research and trading , including through AI agents.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: https://eloedge.com/llms.txt
    x-probed: https://eloedge.com
  train_ai:
    stance: prohibited
    text: Don't use the Service to create, train or improve a product or data feed that competes with it.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: eloedge-com
provenance_date: '2026-11-09'
provider_name: eloedge-com
provider_slug: eloedge-com
slug: eloedge-com-ai-preferences
source_date: '2026-11-09'
source_filename: eloedge-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://eloedge.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: eloedge-com\naid: eloedge-com\nurl: https://eloedge.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Don't use the Service to create, train or improve a product or data feed that competes with it.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: You can use our data for your own research and trading , including through AI agents.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: 'The Service is built so software, including AI agents, can read our data and act on it without a person\n    in the\
  \ loop. If you connect software to the Service: You are responsible for everything it does'\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://eloedge.com/llms.txt\n  x-probed: https://eloedge.com\n"
source_yaml_url: https://artifacts.apis.io/eloedge-com/ai-preferences/eloedge-com-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from eloedge-com's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Prediction-Market
- Trading-Agent
- MCP
- Data Feed
- Platform
---
