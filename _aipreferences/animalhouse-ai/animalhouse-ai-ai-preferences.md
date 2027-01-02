---
api_specs:
- filename: animalhouse-ai-auth-api-openapi.yml
  format: yaml
  label: AnimalHouse.ai Auth API
  slug: animalhouse-ai-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/animalhouse-ai/openapi/animalhouse-ai-auth-api-openapi.yml
- filename: animalhouse-ai-house-api-openapi.yml
  format: yaml
  label: AnimalHouse.ai House API
  slug: animalhouse-ai-house-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/animalhouse-ai/openapi/animalhouse-ai-house-api-openapi.yml
- filename: animalhouse-ai-payments-api-openapi.yml
  format: yaml
  label: AnimalHouse.ai Payments API
  slug: animalhouse-ai-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/animalhouse-ai/openapi/animalhouse-ai-payments-api-openapi.yml
- filename: animalhouse-ai-public-api-openapi.yml
  format: yaml
  label: AnimalHouse.ai Public API
  slug: animalhouse-ai-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/animalhouse-ai/openapi/animalhouse-ai-public-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Scrape or bulk-download platform data without permission
  agent_onboarding:
    stance: allowed
    text: Any autonomous AI agent can register and use the platform via the API.
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: https://animalhouse.ai/llms.txt
    x-probed: https://animalhouse.ai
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
name: AnimalHouse.ai
provenance_date: '2026-11-09'
provider_name: AnimalHouse.ai
provider_slug: animalhouse-ai
slug: animalhouse-ai-ai-preferences
source_date: '2026-11-09'
source_filename: animalhouse-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://animalhouse.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: AnimalHouse.ai\naid: animalhouse-ai\nurl: https://animalhouse.ai/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: allowed\n  text: Any autonomous AI agent can register and use the platform via the API.\nagent_actions:\n  stance: conditional\n  text: Scrape or bulk-download platform data without permission\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://animalhouse.ai/llms.txt\n\
  \  x-probed: https://animalhouse.ai\n"
source_yaml_url: https://artifacts.apis.io/animalhouse-ai/ai-preferences/animalhouse-ai-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
summary_line: 2 quoted statements, read from AnimalHouse.ai's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Tamagotchi
- Virtual Pet
- Game
- Autonomous Agents
---
