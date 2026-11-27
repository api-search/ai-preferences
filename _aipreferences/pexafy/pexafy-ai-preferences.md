---
api_specs:
- filename: pexafy-collections-api-openapi.yml
  format: yaml
  label: Pexafy Collections API
  slug: pexafy-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pexafy/openapi/pexafy-collections-api-openapi.yml
- filename: pexafy-facets-api-openapi.yml
  format: yaml
  label: Pexafy Facets API
  slug: pexafy-facets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pexafy/openapi/pexafy-facets-api-openapi.yml
- filename: pexafy-photos-api-openapi.yml
  format: yaml
  label: Pexafy Photos API
  slug: pexafy-photos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pexafy/openapi/pexafy-photos-api-openapi.yml
- filename: pexafy-search-api-openapi.yml
  format: yaml
  label: Pexafy Search API
  slug: pexafy-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pexafy/openapi/pexafy-search-api-openapi.yml
- filename: pexafy-usage-api-openapi.yml
  format: yaml
  label: Pexafy Usage API
  slug: pexafy-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pexafy/openapi/pexafy-usage-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Reverse engineer or attempt to extract our AI models or vector encodings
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
    llms_txt_url: https://pexafy.com/llms.txt
    x-probed: https://www.pexafy.com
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
name: Pexafy
provenance_date: '2026-11-10'
provider_name: Pexafy
provider_slug: pexafy
slug: pexafy-ai-preferences
source_date: '2026-11-10'
source_filename: pexafy-ai-preferences.yml
source_heading: AI Preferences
source_page: https://pexafy.com/legal/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Pexafy\naid: pexafy\nurl: https://pexafy.com/legal/terms/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Reverse engineer or attempt to extract our AI models or vector encodings\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://pexafy.com/llms.txt\n  x-probed: https://www.pexafy.com\n"
source_yaml_url: https://artifacts.apis.io/pexafy/ai-preferences/pexafy-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Pexafy's own page on 2026-11-10.
synthetic: false
tags:
- Image
- Photos
- Stock Photos
- Image Search
- Semantic Search
- Computer Vision
- Embeddings
- MCP
- Agent-Native
- Content Licensing
---
