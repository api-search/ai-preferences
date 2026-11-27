---
api_specs:
- filename: food-info-recipesapi-api-openapi.yml
  format: yaml
  label: Food Info Recipes API
  slug: food-info-recipesapi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/food-info/openapi/food-info-recipesapi-api-openapi.yml
- filename: food-info-api-v1-api-openapi.yml
  format: yaml
  label: Food Info api v1 API
  slug: food-info-api-v1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/food-info/openapi/food-info-api-v1-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Scrape, mass-download or systematically extract data from the site for commercial redistribution.
  agent_onboarding:
    stance: prohibited
    text: Use automated tools to create accounts or to interact with the service at a rate that degrades it for others.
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
    llms_txt_url: https://food-info.org/llms.txt
    x-probed: https://food-info.org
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
name: Food Info
provenance_date: '2026-11-09'
provider_name: Food Info
provider_slug: food-info
slug: food-info-ai-preferences
source_date: '2026-11-09'
source_filename: food-info-ai-preferences.yml
source_heading: AI Preferences
source_page: https://food-info.org/terms-conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Food Info\naid: food-info\nurl: https://food-info.org/terms-conditions\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: Use automated tools to create accounts or to interact with the service at a rate that degrades it for others.\nagent_actions:\n  stance: prohibited\n  text: Scrape, mass-download or systematically extract data from the site for commercial redistribution.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header:\
  \ false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://food-info.org/llms.txt\n  x-probed: https://food-info.org\n"
source_yaml_url: https://artifacts.apis.io/food-info/ai-preferences/food-info-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
summary_line: 2 quoted statements, read from Food Info's own page on 2026-11-09.
synthetic: false
tags:
- Nutrition
- Food
- food-composition
- Nutrients
- Data
- Open Data
- Dietetics
- Recipes
- Health
- Research
---
