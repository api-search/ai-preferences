---
api_specs:
- filename: heroiclabs-nakama-api-openapi.yml
  format: yaml
  label: Nakama API
  slug: nakama-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heroiclabs/openapi/heroiclabs-nakama-api-openapi.yml
- filename: heroiclabs-console-api-openapi.yml
  format: yaml
  label: Heroic Labs Console API
  slug: heroiclabs-console-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heroiclabs/openapi/heroiclabs-console-api-openapi.yml
- filename: heroiclabs-rpc-api-openapi.yml
  format: yaml
  label: Heroic Labs Rpc API
  slug: heroiclabs-rpc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heroiclabs/openapi/heroiclabs-rpc-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use any robot, spider, scraper or other automated means to access, data-mine, data-crawl, scrap or index the Services in any manner
  agent_onboarding:
    stance: prohibited
    text: create accounts with automation or register accounts in bulk account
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
    llms_txt_url: https://heroiclabs.com/llms.txt
    x-probed: https://heroiclabs.com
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
name: Heroic Labs
provenance_date: '2026-11-09'
provider_name: Heroic Labs
provider_slug: heroiclabs
slug: heroiclabs-ai-preferences
source_date: '2026-11-09'
source_filename: heroiclabs-ai-preferences.yml
source_heading: AI Preferences
source_page: https://heroiclabs.com/tos.txt
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Heroic Labs\naid: heroiclabs\nurl: https://heroiclabs.com/tos.txt\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: create accounts with automation or register accounts in bulk account\nagent_actions:\n  stance: prohibited\n  text: use any robot, spider, scraper or other automated means to access, data-mine, data-crawl, scrap or index\n    the Services in any manner\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n\
  \  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://heroiclabs.com/llms.txt\n  x-probed: https://heroiclabs.com\n"
source_yaml_url: https://artifacts.apis.io/heroiclabs/ai-preferences/heroiclabs-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
summary_line: 2 quoted statements, read from Heroic Labs's own page on 2026-11-09.
synthetic: false
tags:
- Game Backend
- Multiplayer
- Real-Time
- WebSocket
- Matchmaking
- Leaderboards
- Social Gaming
- Open Source
- LiveOps
- gRPC
---
