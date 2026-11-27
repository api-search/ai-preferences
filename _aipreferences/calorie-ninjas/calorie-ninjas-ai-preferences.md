---
api_specs:
- filename: calorie-ninjas-imagetextnutrition-api-openapi.yml
  format: yaml
  label: CalorieNinjas Imagetextnutrition API
  slug: calorie-ninjas-imagetextnutrition-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/calorie-ninjas/openapi/calorie-ninjas-imagetextnutrition-api-openapi.yml
- filename: calorie-ninjas-nutrition-api-openapi.yml
  format: yaml
  label: CalorieNinjas Nutrition API
  slug: calorie-ninjas-nutrition-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/calorie-ninjas/openapi/calorie-ninjas-nutrition-api-openapi.yml
- filename: calorie-ninjas-recipe-api-openapi.yml
  format: yaml
  label: CalorieNinjas Recipe API
  slug: calorie-ninjas-recipe-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/calorie-ninjas/openapi/calorie-ninjas-recipe-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: you will not access the Site through automated or non-human means, whether through a bot, script or otherwise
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
    x-probed: https://www.calorieninjas.com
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
name: CalorieNinjas
provenance_date: '2026-11-09'
provider_name: CalorieNinjas
provider_slug: calorie-ninjas
slug: calorie-ninjas-ai-preferences
source_date: '2026-11-09'
source_filename: calorie-ninjas-ai-preferences.yml
source_heading: AI Preferences
source_page: https://calorieninjas.com/tos
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: CalorieNinjas\naid: calorie-ninjas\nurl: https://calorieninjas.com/tos\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: you will not access the Site through automated or non-human means, whether through a bot, script or otherwise\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.calorieninjas.com\n"
source_yaml_url: https://artifacts.apis.io/calorie-ninjas/ai-preferences/calorie-ninjas-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from CalorieNinjas's own page on 2026-11-09.
synthetic: false
tags:
- Beverages
- Food
- Image Recognition
- Nutrition
- Recipes
---
