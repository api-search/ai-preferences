---
api_specs:
- filename: popsql-data-catalog-api-openapi.yml
  format: yaml
  label: PopSQL Data Catalog API
  slug: popsql-data-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/popsql/openapi/popsql-data-catalog-api-openapi.yml
- filename: popsql-query-runs-api-openapi.yml
  format: yaml
  label: PopSQL Query Runs API
  slug: popsql-query-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/popsql/openapi/popsql-query-runs-api-openapi.yml
claim_count: 1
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
    text: By choosing to opt-in, enabling and using AI Features (such as AI Chat and others), you agree that we may share certain data with Third Party Websites to facilitate the provision of AI Features
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://popsql.com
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
name: PopSQL
provenance_date: '2026-11-10'
provider_name: PopSQL
provider_slug: popsql
slug: popsql-ai-preferences
source_date: '2026-11-10'
source_filename: popsql-ai-preferences.yml
source_heading: AI Preferences
source_page: https://popsql.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: PopSQL\naid: popsql\nurl: https://popsql.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: By choosing to opt-in, enabling and using AI Features (such as AI Chat and others), you agree that we may\n    share certain data with Third Party Websites to facilitate the provision of AI Features\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals:\
  \ false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://popsql.com\n"
source_yaml_url: https://artifacts.apis.io/popsql/ai-preferences/popsql-ai-preferences.yml
stated_fields:
- ai_use
summary_line: 1 quoted statement, read from PopSQL's own page on 2026-11-10.
synthetic: false
tags:
- Company
- SQL
- Collaboration
- Data Analytics
- Cloud
---
