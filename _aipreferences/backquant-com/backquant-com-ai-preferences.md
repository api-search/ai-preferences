---
api_specs:
- filename: backquant-com-api-openapi.json
  format: json
  label: BackQuant API v2 API
  slug: backquant-api-v2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/backquant-com/openapi/_original/backquant-com-api-openapi.json
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Uses automated means (bots, scrapers, spiders) to access or collect data from the Service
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
    llms_txt_url: https://www.backquant.com/llms.txt
    x-probed: https://backquant.com
  train_ai:
    stance: prohibited
    text: Uses outputs, signals, charts, or data from the Service to train, build, calibrate, or improve any model, algorithm, or analytical system
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: BackQuant
provenance_date: '2026-11-09'
provider_name: BackQuant
provider_slug: backquant-com
slug: backquant-com-ai-preferences
source_date: '2026-11-09'
source_filename: backquant-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.backquant.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: BackQuant\naid: backquant-com\nurl: https://www.backquant.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Uses outputs, signals, charts, or data from the Service to train, build, calibrate, or improve any model,\n    algorithm, or analytical system\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Uses automated means (bots, scrapers, spiders) to access or collect data from the Service\nagent_purchases:\n  stance: unstated\n  text: null\n\
  signals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.backquant.com/llms.txt\n  x-probed: https://backquant.com\n"
source_yaml_url: https://artifacts.apis.io/backquant-com/ai-preferences/backquant-com-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from BackQuant's own page on 2026-11-09.
synthetic: false
tags:
- Finance
- Trading
- Options
- Cryptocurrency
- Analytics
---
