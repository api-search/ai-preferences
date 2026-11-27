---
api_specs:
- filename: bike4mind-com-openapi.json
  format: json
  label: Bike4Mind API
  slug: bike4mind-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bike4mind-com/openapi/bike4mind-com-openapi.json
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: allowed
    text: Automated access by agents, scripts, and API clients is welcome, within the published rate limits and the terms at bike4mind.com/agents.txt.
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
    llms_txt_url: https://bike4mind.com/llms.txt
    x-probed: https://bike4mind.com
  train_ai:
    stance: prohibited
    text: We do not train models on your content.
  train_genai:
    stance: prohibited
    text: We do not train models on your content.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Bike4Mind
provenance_date: '2026-11-09'
provider_name: Bike4Mind
provider_slug: bike4mind-com
slug: bike4mind-com-ai-preferences
source_date: '2026-11-09'
source_filename: bike4mind-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://bike4mind.com/tos
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Bike4Mind\naid: bike4mind-com\nurl: https://bike4mind.com/tos\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We do not train models on your content.\ntrain_genai:\n  stance: prohibited\n  text: We do not train models on your content.\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: allowed\n  text: Automated access by agents, scripts, and API clients is welcome, within the published rate limits and the\n    terms at bike4mind.com/agents.txt.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header:\
  \ false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://bike4mind.com/llms.txt\n  x-probed: https://bike4mind.com\n"
source_yaml_url: https://artifacts.apis.io/bike4mind-com/ai-preferences/bike4mind-com-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_actions
summary_line: 3 quoted statements, read from Bike4Mind's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Open Source
- Platform
- Workbench
---
