---
api_specs:
- filename: chess-com-clubs-api-openapi.yml
  format: yaml
  label: Chess.com Clubs API
  slug: chess-com-clubs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chess-com/openapi/chess-com-clubs-api-openapi.yml
- filename: chess-com-countries-api-openapi.yml
  format: yaml
  label: Chess.com Countries API
  slug: chess-com-countries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chess-com/openapi/chess-com-countries-api-openapi.yml
- filename: chess-com-games-api-openapi.yml
  format: yaml
  label: Chess.com Games API
  slug: chess-com-games-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chess-com/openapi/chess-com-games-api-openapi.yml
- filename: chess-com-leaderboards-api-openapi.yml
  format: yaml
  label: Chess.com Leaderboards API
  slug: chess-com-leaderboards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chess-com/openapi/chess-com-leaderboards-api-openapi.yml
- filename: chess-com-matches-api-openapi.yml
  format: yaml
  label: Chess.com Matches API
  slug: chess-com-matches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chess-com/openapi/chess-com-matches-api-openapi.yml
- filename: chess-com-players-api-openapi.yml
  format: yaml
  label: Chess.com Players API
  slug: chess-com-players-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chess-com/openapi/chess-com-players-api-openapi.yml
- filename: chess-com-puzzles-api-openapi.yml
  format: yaml
  label: Chess.com Puzzles API
  slug: chess-com-puzzles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chess-com/openapi/chess-com-puzzles-api-openapi.yml
- filename: chess-com-streamers-api-openapi.yml
  format: yaml
  label: Chess.com Streamers API
  slug: chess-com-streamers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chess-com/openapi/chess-com-streamers-api-openapi.yml
- filename: chess-com-titled-players-api-openapi.yml
  format: yaml
  label: Chess.com Titled Players API
  slug: chess-com-titled-players-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chess-com/openapi/chess-com-titled-players-api-openapi.yml
- filename: chess-com-tournaments-api-openapi.yml
  format: yaml
  label: Chess.com Tournaments API
  slug: chess-com-tournaments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chess-com/openapi/chess-com-tournaments-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use any robot, spider, site search/retrieval application, or other manual or automatic device or process to retrieve, index
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: We allow publicly accessible search engines and AI answer engines to index publicly available pages of the Services solely for the purpose of generating search results or answer outputs for end users
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.chess.com
  train_ai:
    stance: prohibited
    text: You may not use automated or artificial intelligence (AI) tools to access, scan, scrape, data mine, copy, or use the materials or content in the Services
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Chess.com
provenance_date: '2026-11-09'
provider_name: Chess.com
provider_slug: chess-com
slug: chess-com-ai-preferences
source_date: '2026-11-09'
source_filename: chess-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.chess.com/legal/user-agreement
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Chess.com\naid: chess-com\nurl: https://www.chess.com/legal/user-agreement\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: prohibited\n  text: You may not use automated or artificial intelligence (AI) tools to access, scan, scrape, data mine, copy,\n    or use the materials or content in the Services\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: We allow publicly accessible search engines and AI answer engines to index publicly available pages of the\n    Services solely for the purpose of generating search results or answer outputs for end users\n\
  agent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use any robot, spider, site search/retrieval application, or other manual or automatic device or process\n    to retrieve, index\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.chess.com\n"
source_yaml_url: https://artifacts.apis.io/chess-com/ai-preferences/chess-com-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Chess.com's own page on 2026-11-09.
synthetic: false
tags:
- Chess
- Gaming
- Online Games
- Sports
- Community
- Education
---
