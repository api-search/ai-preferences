---
api_specs:
- filename: yoku-app-openapi-generated.yml
  format: yaml
  label: yoku-app API
  slug: yoku-app-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yoku-app/openapi/_ae-authored/yoku-app-openapi-generated.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Scrape, bulk-export, or replicate datasets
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
    x-probed: https://www.yoku.app
  train_ai:
    stance: conditional
    text: Use the Service to build or train a competing product
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: yoku-app
provenance_date: '2026-11-10'
provider_name: yoku-app
provider_slug: yoku-app
slug: yoku-app-ai-preferences
source_date: '2026-11-10'
source_filename: yoku-app-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.yoku.app/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: yoku-app\naid: yoku-app\nurl: https://www.yoku.app/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: Use the Service to build or train a competing product\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Scrape, bulk-export, or replicate datasets\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.yoku.app\n"
source_yaml_url: https://artifacts.apis.io/yoku-app/ai-preferences/yoku-app-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from yoku-app's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Brands
- Data
- Software-as-a-Service
---
