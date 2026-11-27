---
api_specs:
- filename: end-game-threads-api-openapi.yml
  format: yaml
  label: Endgame Threads API
  slug: end-game-threads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/end-game/openapi/end-game-threads-api-openapi.yml
- filename: end-game-internal-api-openapi.yml
  format: yaml
  label: Endgame Internal API
  slug: end-game-internal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/end-game/openapi/end-game-internal-api-openapi.yml
- filename: end-game-protected-static-api-openapi.yml
  format: yaml
  label: Endgame Protected Static API
  slug: end-game-protected-static-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/end-game/openapi/end-game-protected-static-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: unstated
    text: null
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: The Services may enable Customer to use certain features that implement one or more generative artificial intelligence models or tools
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.endgame.io/llms.txt
    x-probed: https://www.endgame.io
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
name: Endgame
provenance_date: '2026-11-09'
provider_name: Endgame
provider_slug: end-game
slug: end-game-ai-preferences
source_date: '2026-11-09'
source_filename: end-game-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.endgame.io/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Endgame\naid: end-game\nurl: https://www.endgame.io/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: The Services may enable Customer to use certain features that implement one or more generative artificial\n    intelligence models or tools\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.endgame.io/llms.txt\n\
  \  x-probed: https://www.endgame.io\n"
source_yaml_url: https://artifacts.apis.io/end-game/ai-preferences/end-game-ai-preferences.yml
stated_fields:
- ai_use
summary_line: 1 quoted statement, read from Endgame's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Sales
- Revenue Intelligence
- Go-To-Market
- Artificial Intelligence
- Agents
- MCP
- Knowledge Graph
- CRM
- Conversation Intelligence
- A2A
---
