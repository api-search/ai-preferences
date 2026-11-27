---
api_specs:
- filename: meal-planner-online.openapi.json
  format: json
  label: Meal Planner Read-only API
  slug: meal-planner-read-only-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/meal-planner-online/openapi/meal-planner-online.openapi.json
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Do not misuse forms or APIs, bypass access or usage limits, interfere with security, scrape private content, or impersonate others.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: Meal plans, recipes, images, grocery lists, translations and imported transcriptions may use AI and may be inaccurate, incomplete or unsuitable.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.meal-planner.online/llms.txt
    x-probed: https://www.meal-planner.online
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
name: meal-planner-online
provenance_date: '2026-11-10'
provider_name: meal-planner-online
provider_slug: meal-planner-online
slug: meal-planner-online-ai-preferences
source_date: '2026-11-10'
source_filename: meal-planner-online-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.meal-planner.online/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: meal-planner-online\naid: meal-planner-online\nurl: https://www.meal-planner.online/terms/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Meal plans, recipes, images, grocery lists, translations and imported transcriptions may use AI and may\n    be inaccurate, incomplete or unsuitable.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Do not misuse forms or APIs, bypass access or usage limits, interfere with security, scrape private content,\n    or\
  \ impersonate others.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.meal-planner.online/llms.txt\n  x-probed: https://www.meal-planner.online\n"
source_yaml_url: https://artifacts.apis.io/meal-planner-online/ai-preferences/meal-planner-online-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from meal-planner-online's own page on 2026-11-10.
synthetic: false
tags:
- Meal Planning
- Family
- Canada
- Subscription
- Cooking
---
