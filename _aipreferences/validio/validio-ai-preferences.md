---
api_specs:
- filename: validio-openapi-generated.yml
  format: yaml
  label: Validio API
  slug: validio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/validio/openapi/_ae-authored/validio-openapi-generated.yml
- filename: validio-export-api-openapi.yml
  format: yaml
  label: Validio Export API
  slug: validio-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/validio/openapi/validio-export-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Using or launching any automated system, including without limitation robots, crawlers and similar applications to collect and compile content from the Website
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
    x-probed: https://validio.io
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
name: Validio
provenance_date: '2026-11-10'
provider_name: Validio
provider_slug: validio
slug: validio-ai-preferences
source_date: '2026-11-10'
source_filename: validio-ai-preferences.yml
source_heading: AI Preferences
source_page: https://validio.io/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Validio\naid: validio\nurl: https://validio.io/terms-of-use\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Using or launching any automated system, including without limitation robots, crawlers and similar applications\n    to collect and compile content from the Website\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url:\
  \ null\n  llms_txt_url: null\n  x-probed: https://validio.io\n"
source_yaml_url: https://artifacts.apis.io/validio/ai-preferences/validio-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Validio's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Data Quality
- Observability
- Data Lineage
- Artificial Intelligence
---
