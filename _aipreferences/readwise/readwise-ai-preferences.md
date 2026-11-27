---
api_specs:
- filename: readwise-openapi-generated.yml
  format: yaml
  label: Readwise API
  slug: readwise-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/readwise/openapi/_ae-authored/readwise-openapi-generated.yml
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: conditional
    text: use data mining, robots, scrapers, or similar automated tools to gather information from the Service, other than through the APIs and MCP servers we provide
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: running features you choose to use, including AI features
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://readwise.io
  train_ai:
    stance: prohibited
    text: None of these licenses allow us to use your User Content, whether private or public, to train large language models or other generative AI models, or to authorize anyone else to do so.
  train_genai:
    stance: prohibited
    text: None of these licenses allow us to use your User Content, whether private or public, to train large language models or other generative AI models, or to authorize anyone else to do so.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Readwise
provenance_date: '2026-11-10'
provider_name: Readwise
provider_slug: readwise
slug: readwise-ai-preferences
source_date: '2026-11-10'
source_filename: readwise-ai-preferences.yml
source_heading: AI Preferences
source_page: https://readwise.io/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Readwise\naid: readwise\nurl: https://readwise.io/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: None of these licenses allow us to use your User Content, whether private or public, to train large language\n    models or other generative AI models, or to authorize anyone else to do so.\ntrain_genai:\n  stance: prohibited\n  text: None of these licenses allow us to use your User Content, whether private or public, to train large language\n    models or other generative AI models, or to authorize anyone else to do so.\nai_use:\n  stance: conditional\n  text: running features\
  \ you choose to use, including AI features\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: use data mining, robots, scrapers, or similar automated tools to gather information from the Service, other\n    than through the APIs and MCP servers we provide\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://readwise.io\n"
source_yaml_url: https://artifacts.apis.io/readwise/ai-preferences/readwise-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
- agent_actions
summary_line: 4 quoted statements, read from Readwise's own page on 2026-11-10.
synthetic: false
tags:
- Reading
- Productivity
- Knowledge Management
- Software-as-a-Service
---
