---
api_specs:
- filename: spoken-md-balance-api-openapi.yml
  format: yaml
  label: spoken-md Balance API
  slug: spoken-md-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spoken-md/openapi/spoken-md-balance-api-openapi.yml
- filename: spoken-md-buy-api-openapi.yml
  format: yaml
  label: spoken-md Buy API
  slug: spoken-md-buy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spoken-md/openapi/spoken-md-buy-api-openapi.yml
- filename: spoken-md-following-api-openapi.yml
  format: yaml
  label: spoken-md Following API
  slug: spoken-md-following-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spoken-md/openapi/spoken-md-following-api-openapi.yml
- filename: spoken-md-new-api-openapi.yml
  format: yaml
  label: spoken-md New API
  slug: spoken-md-new-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spoken-md/openapi/spoken-md-new-api-openapi.yml
- filename: spoken-md-podcasts-api-openapi.yml
  format: yaml
  label: spoken-md Podcasts API
  slug: spoken-md-podcasts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spoken-md/openapi/spoken-md-podcasts-api-openapi.yml
- filename: spoken-md-search-api-openapi.yml
  format: yaml
  label: spoken-md Search API
  slug: spoken-md-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spoken-md/openapi/spoken-md-search-api-openapi.yml
- filename: spoken-md-top-up-api-openapi.yml
  format: yaml
  label: spoken-md Top Up API
  slug: spoken-md-top-up-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spoken-md/openapi/spoken-md-top-up-api-openapi.yml
- filename: spoken-md-transcripts-api-openapi.yml
  format: yaml
  label: spoken-md Transcripts API
  slug: spoken-md-transcripts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spoken-md/openapi/spoken-md-transcripts-api-openapi.yml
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
    stance: allowed
    text: Keep the transcripts you fetch for as long as you like — including in a permanent personal or internal archive, a knowledge base, a vector store, or an LLM's context window.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: https://spoken.md/llms.txt
    x-probed: https://spoken.md
  train_ai:
    stance: prohibited
    text: use transcripts fetched from Spoken to build or train a competing transcript or podcast-data API.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: spoken-md
provenance_date: '2026-11-10'
provider_name: spoken-md
provider_slug: spoken-md
slug: spoken-md-ai-preferences
source_date: '2026-11-10'
source_filename: spoken-md-ai-preferences.yml
source_heading: AI Preferences
source_page: https://spoken.md/terms.html
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: spoken-md\naid: spoken-md\nurl: https://spoken.md/terms.html\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: use transcripts fetched from Spoken to build or train a competing transcript or podcast-data API.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Keep the transcripts you fetch for as long as you like — including in a permanent personal or internal archive,\n    a knowledge base, a vector store, or an LLM's context window.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n\
  \  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://spoken.md/llms.txt\n  x-probed: https://spoken.md\n"
source_yaml_url: https://artifacts.apis.io/spoken-md/ai-preferences/spoken-md-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
summary_line: 2 quoted statements, read from spoken-md's own page on 2026-11-10.
synthetic: false
tags:
- Podcasts
- Transcripts
- Markdown
- Artificial Intelligence
---
