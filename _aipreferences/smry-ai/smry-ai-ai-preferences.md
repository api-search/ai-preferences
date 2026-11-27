---
api_specs:
- filename: smry-ai-account-api-openapi.yml
  format: yaml
  label: smry-ai Account API
  slug: smry-ai-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smry-ai/openapi/smry-ai-account-api-openapi.yml
- filename: smry-ai-articles-api-openapi.yml
  format: yaml
  label: smry-ai Articles API
  slug: smry-ai-articles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smry-ai/openapi/smry-ai-articles-api-openapi.yml
- filename: smry-ai-collections-api-openapi.yml
  format: yaml
  label: smry-ai Collections API
  slug: smry-ai-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smry-ai/openapi/smry-ai-collections-api-openapi.yml
- filename: smry-ai-consumers-api-openapi.yml
  format: yaml
  label: smry-ai Consumers API
  slug: smry-ai-consumers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smry-ai/openapi/smry-ai-consumers-api-openapi.yml
- filename: smry-ai-feeds-api-openapi.yml
  format: yaml
  label: smry-ai Feeds API
  slug: smry-ai-feeds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smry-ai/openapi/smry-ai-feeds-api-openapi.yml
- filename: smry-ai-library-api-openapi.yml
  format: yaml
  label: smry-ai Library API
  slug: smry-ai-library-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smry-ai/openapi/smry-ai-library-api-openapi.yml
- filename: smry-ai-monitors-api-openapi.yml
  format: yaml
  label: smry-ai Monitors API
  slug: smry-ai-monitors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smry-ai/openapi/smry-ai-monitors-api-openapi.yml
- filename: smry-ai-public-reading-api-openapi.yml
  format: yaml
  label: smry-ai Public reading API
  slug: smry-ai-public-reading-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smry-ai/openapi/smry-ai-public-reading-api-openapi.yml
- filename: smry-ai-scouting-api-openapi.yml
  format: yaml
  label: smry-ai Scouting API
  slug: smry-ai-scouting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smry-ai/openapi/smry-ai-scouting-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use unauthorized bots, scraping, or automated means to access the Service, harvest information, or create accounts
  agent_onboarding:
    stance: prohibited
    text: Use unauthorized bots, scraping, or automated means to access the Service, harvest information, or create accounts
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: create summaries and other AI-assisted outputs
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://smry.ai/llms.txt
    x-probed: https://smry.ai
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
name: smry-ai
provenance_date: '2026-11-10'
provider_name: smry-ai
provider_slug: smry-ai
slug: smry-ai-ai-preferences
source_date: '2026-11-10'
source_filename: smry-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://smry.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: smry-ai\naid: smry-ai\nurl: https://smry.ai/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: create summaries and other AI-assisted outputs\nagent_onboarding:\n  stance: prohibited\n  text: Use unauthorized bots, scraping, or automated means to access the Service, harvest information, or create\n    accounts\nagent_actions:\n  stance: prohibited\n  text: Use unauthorized bots, scraping, or automated means to access the Service, harvest information, or create\n    accounts\nagent_purchases:\n  stance:\
  \ unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://smry.ai/llms.txt\n  x-probed: https://smry.ai\n"
source_yaml_url: https://artifacts.apis.io/smry-ai/ai-preferences/smry-ai-ai-preferences.yml
stated_fields:
- ai_use
- agent_onboarding
- agent_actions
summary_line: 3 quoted statements, read from smry-ai's own page on 2026-11-10.
synthetic: false
tags:
- Artificial Intelligence
- News
- RSS
- Summarization
- Productivity
---
