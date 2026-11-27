---
api_specs:
- filename: nutrientsdb-foods-api-openapi.yml
  format: yaml
  label: NutrientsDB Foods API
  slug: nutrientsdb-foods-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nutrientsdb/openapi/nutrientsdb-foods-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: unstated
    text: null
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: provided the Compilation itself is not made available to end-users as a raw downloadable file and the applicable Source Licenses are followed.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.nutrientsdb.com
  train_ai:
    stance: allowed
    text: Analytics, product development, model training, and research.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: NutrientsDB
provenance_date: '2026-11-10'
provider_name: NutrientsDB
provider_slug: nutrientsdb
slug: nutrientsdb-ai-preferences
source_date: '2026-11-10'
source_filename: nutrientsdb-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.nutrientsdb.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: NutrientsDB\naid: nutrientsdb\nurl: https://www.nutrientsdb.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: allowed\n  text: Analytics, product development, model training, and research.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: provided the Compilation itself is not made available to end-users as a raw downloadable file and the applicable\n    Source Licenses are followed.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header:\
  \ false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.nutrientsdb.com\n"
source_yaml_url: https://artifacts.apis.io/nutrientsdb/ai-preferences/nutrientsdb-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
summary_line: 2 quoted statements, read from NutrientsDB's own page on 2026-11-10.
synthetic: false
tags:
- Nutrition
- Food
- Nutrients
- food-composition
- Data
- Search
- Sample Data
- Datasets
- ai-builders
- Reference Data
- Open Data
- keyless-api
---
