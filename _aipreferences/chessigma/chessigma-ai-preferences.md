---
api_specs:
- filename: chessigma-daily-puzzle-api-openapi.yml
  format: yaml
  label: Chessigma Daily Puzzle API
  slug: chessigma-daily-puzzle-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chessigma/openapi/chessigma-daily-puzzle-api-openapi.yml
- filename: chessigma-elo-calculator-api-openapi.yml
  format: yaml
  label: Chessigma Elo Calculator API
  slug: chessigma-elo-calculator-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chessigma/openapi/chessigma-elo-calculator-api-openapi.yml
- filename: chessigma-game-api-openapi.yml
  format: yaml
  label: Chessigma Game API
  slug: chessigma-game-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chessigma/openapi/chessigma-game-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Scrape or harvest data at a rate that burdens our infrastructure.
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
    llms_txt_url: https://www.chessigma.com/llms.txt
    x-probed: https://www.chessigma.com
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
name: Chessigma
provenance_date: '2026-11-09'
provider_name: Chessigma
provider_slug: chessigma
slug: chessigma-ai-preferences
source_date: '2026-11-09'
source_filename: chessigma-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.chessigma.com/tos
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Chessigma\naid: chessigma\nurl: https://www.chessigma.com/tos\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Scrape or harvest data at a rate that burdens our infrastructure.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.chessigma.com/llms.txt\n  x-probed: https://www.chessigma.com\n"
source_yaml_url: https://artifacts.apis.io/chessigma/ai-preferences/chessigma-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Chessigma's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Chess
- Free
- No Auth
---
