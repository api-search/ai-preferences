---
api_specs:
- filename: spaitial-files-api-openapi.yml
  format: yaml
  label: SpAItial Files API
  slug: spaitial-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spaitial/openapi/spaitial-files-api-openapi.yml
- filename: spaitial-models-api-openapi.yml
  format: yaml
  label: SpAItial Models API
  slug: spaitial-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spaitial/openapi/spaitial-models-api-openapi.yml
- filename: spaitial-panoramas-api-openapi.yml
  format: yaml
  label: SpAItial Panoramas API
  slug: spaitial-panoramas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spaitial/openapi/spaitial-panoramas-api-openapi.yml
- filename: spaitial-worlds-api-openapi.yml
  format: yaml
  label: SpAItial Worlds API
  slug: spaitial-worlds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spaitial/openapi/spaitial-worlds-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: access the Services by any means other than by SpAItial's currently available interface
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
    content_signals: true
    llms_txt_url: https://spaitial.ai/llms.txt
    x-probed: https://www.spaitial.ai
  train_ai:
    stance: conditional
    text: use Generated Content to train, develop, or assist in developing an artificial intelligence or machine learning model that competes with the Services or the Underlying Model, without SpAItial's prior written consent
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: SpAItial
provenance_date: '2026-11-10'
provider_name: SpAItial
provider_slug: spaitial
slug: spaitial-ai-preferences
source_date: '2026-11-10'
source_filename: spaitial-ai-preferences.yml
source_heading: AI Preferences
source_page: https://spaitial.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: SpAItial\naid: spaitial\nurl: https://spaitial.ai/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: use Generated Content to train, develop, or assist in developing an artificial intelligence or machine learning\n    model that competes with the Services or the Underlying Model, without SpAItial's prior written consent\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: access the Services by any means other than by SpAItial's currently available\
  \ interface\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://spaitial.ai/llms.txt\n  x-probed: https://www.spaitial.ai\n"
source_yaml_url: https://artifacts.apis.io/spaitial/ai-preferences/spaitial-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from SpAItial's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Spatial AI
- World Models
- 3D
- Gaussian Splatting
- Generative AI
- Developer API
- MCP
---
