---
api_specs:
- filename: hypixel-housing-api-openapi.yml
  format: yaml
  label: Hypixel Housing API
  slug: hypixel-housing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hypixel/openapi/hypixel-housing-api-openapi.yml
- filename: hypixel-other-api-openapi.yml
  format: yaml
  label: Hypixel Other API
  slug: hypixel-other-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hypixel/openapi/hypixel-other-api-openapi.yml
- filename: hypixel-player-data-api-openapi.yml
  format: yaml
  label: Hypixel Player Data API
  slug: hypixel-player-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hypixel/openapi/hypixel-player-data-api-openapi.yml
- filename: hypixel-resources-api-openapi.yml
  format: yaml
  label: Hypixel Resources API
  slug: hypixel-resources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hypixel/openapi/hypixel-resources-api-openapi.yml
- filename: hypixel-skyblock-api-openapi.yml
  format: yaml
  label: Hypixel SkyBlock API
  slug: hypixel-skyblock-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hypixel/openapi/hypixel-skyblock-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use robots, spiders, crawlers, man-in-the-middle software, or any other automated process to access, use, reverse engineer, or manipulate the Services, Accounts, In-App Purchases, or Hypixel;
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
    llms_txt_url: null
    x-probed: https://hypixel.net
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
name: Hypixel
provenance_date: '2026-11-09'
provider_name: Hypixel
provider_slug: hypixel
slug: hypixel-ai-preferences
source_date: '2026-11-09'
source_filename: hypixel-ai-preferences.yml
source_heading: AI Preferences
source_page: https://hypixel.net/tos
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Hypixel\naid: hypixel\nurl: https://hypixel.net/tos\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use robots, spiders, crawlers, man-in-the-middle software, or any other automated process to access, use,\n    reverse engineer, or manipulate the Services, Accounts, In-App Purchases, or Hypixel;\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals:\
  \ false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://hypixel.net\n"
source_yaml_url: https://artifacts.apis.io/hypixel/ai-preferences/hypixel-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Hypixel's own page on 2026-11-09.
synthetic: false
tags:
- Gaming
- Minecraft
- Player Stats
- Leaderboards
- Sky Block
- Public APIs
- Video Games
---
