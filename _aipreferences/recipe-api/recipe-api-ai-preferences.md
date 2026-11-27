---
api_specs:
- filename: recipe-api-discovery-api-openapi.yml
  format: yaml
  label: Recipe API Discovery API
  slug: recipe-api-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recipe-api/openapi/recipe-api-discovery-api-openapi.yml
- filename: recipe-api-image-generation-api-openapi.yml
  format: yaml
  label: Recipe API Image Generation API
  slug: recipe-api-image-generation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recipe-api/openapi/recipe-api-image-generation-api-openapi.yml
- filename: recipe-api-ingredients-api-openapi.yml
  format: yaml
  label: Recipe API Ingredients API
  slug: recipe-api-ingredients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recipe-api/openapi/recipe-api-ingredients-api-openapi.yml
- filename: recipe-api-public-api-openapi.yml
  format: yaml
  label: Recipe API Public API
  slug: recipe-api-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recipe-api/openapi/recipe-api-public-api-openapi.yml
- filename: recipe-api-recipes-api-openapi.yml
  format: yaml
  label: Recipe API Recipes API
  slug: recipe-api-recipes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recipe-api/openapi/recipe-api-recipes-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Systematically scrape or harvest data beyond your plan's rate limits
  agent_onboarding:
    stance: prohibited
    text: Use automated means to create accounts or generate API keys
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
    llms_txt_url: https://recipe-api.com/llms.txt
    x-probed: https://recipe-api.com
  train_ai:
    stance: prohibited
    text: Use Service data to train, fine-tune, evaluate, benchmark, or develop machine learning or artificial intelligence models without a separate written license
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Recipe API
provenance_date: '2026-11-10'
provider_name: Recipe API
provider_slug: recipe-api
slug: recipe-api-ai-preferences
source_date: '2026-11-10'
source_filename: recipe-api-ai-preferences.yml
source_heading: AI Preferences
source_page: https://recipe-api.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Recipe API\naid: recipe-api\nurl: https://recipe-api.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Use Service data to train, fine-tune, evaluate, benchmark, or develop machine learning or artificial intelligence\n    models without a separate written license\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: Use automated means to create accounts or generate API keys\nagent_actions:\n  stance: prohibited\n  text: Systematically scrape or harvest data beyond your plan's rate limits\nagent_purchases:\n\
  \  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://recipe-api.com/llms.txt\n  x-probed: https://recipe-api.com\n"
source_yaml_url: https://artifacts.apis.io/recipe-api/ai-preferences/recipe-api-ai-preferences.yml
stated_fields:
- train_ai
- agent_onboarding
- agent_actions
summary_line: 3 quoted statements, read from Recipe API's own page on 2026-11-10.
synthetic: false
tags:
- Recipes
- Food
- Nutrition
- Ingredients
- Data
- Generative AI
- MCP
- Agents
---
