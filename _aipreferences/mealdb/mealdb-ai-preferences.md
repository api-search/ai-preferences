---
api_specs:
- filename: mealdb-categories-php-api-openapi.yml
  format: yaml
  label: TheMealDB Categories.php API
  slug: mealdb-categories-php-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mealdb/openapi/mealdb-categories-php-api-openapi.yml
- filename: mealdb-filter-php-api-openapi.yml
  format: yaml
  label: TheMealDB Filter.php API
  slug: mealdb-filter-php-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mealdb/openapi/mealdb-filter-php-api-openapi.yml
- filename: mealdb-list-php-api-openapi.yml
  format: yaml
  label: TheMealDB List.php API
  slug: mealdb-list-php-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mealdb/openapi/mealdb-list-php-api-openapi.yml
- filename: mealdb-lookup-php-api-openapi.yml
  format: yaml
  label: TheMealDB Lookup.php API
  slug: mealdb-lookup-php-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mealdb/openapi/mealdb-lookup-php-api-openapi.yml
- filename: mealdb-premium-api-openapi.yml
  format: yaml
  label: TheMealDB Premium API
  slug: mealdb-premium-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mealdb/openapi/mealdb-premium-api-openapi.yml
- filename: mealdb-random-php-api-openapi.yml
  format: yaml
  label: TheMealDB Random.php API
  slug: mealdb-random-php-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mealdb/openapi/mealdb-random-php-api-openapi.yml
- filename: mealdb-search-php-api-openapi.yml
  format: yaml
  label: TheMealDB Search.php API
  slug: mealdb-search-php-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mealdb/openapi/mealdb-search-php-api-openapi.yml
- filename: mealdb-discovery-api-openapi.yml
  format: yaml
  label: TheMealDB Discovery API
  slug: mealdb-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mealdb/openapi/mealdb-discovery-api-openapi.yml
- filename: mealdb-filter-api-openapi.yml
  format: yaml
  label: TheMealDB Filter API
  slug: mealdb-filter-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mealdb/openapi/mealdb-filter-api-openapi.yml
- filename: mealdb-lists-api-openapi.yml
  format: yaml
  label: TheMealDB Lists API
  slug: mealdb-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mealdb/openapi/mealdb-lists-api-openapi.yml
- filename: mealdb-lookup-api-openapi.yml
  format: yaml
  label: TheMealDB Lookup API
  slug: mealdb-lookup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mealdb/openapi/mealdb-lookup-api-openapi.yml
- filename: mealdb-search-api-openapi.yml
  format: yaml
  label: TheMealDB Search API
  slug: mealdb-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mealdb/openapi/mealdb-search-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Please do not scrape our website.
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
    x-probed: https://www.themealdb.com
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
name: TheMealDB
provenance_date: '2026-11-10'
provider_name: TheMealDB
provider_slug: mealdb
slug: mealdb-ai-preferences
source_date: '2026-11-10'
source_filename: mealdb-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.themealdb.com/terms_of_use.php
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: TheMealDB\naid: mealdb\nurl: https://www.themealdb.com/terms_of_use.php\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Please do not scrape our website.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.themealdb.com\n"
source_yaml_url: https://artifacts.apis.io/mealdb/ai-preferences/mealdb-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from TheMealDB's own page on 2026-11-10.
synthetic: false
tags:
- Food
- Recipes
- Meals
- Cooking
- Ingredients
- Cuisine
- Open Data
---
