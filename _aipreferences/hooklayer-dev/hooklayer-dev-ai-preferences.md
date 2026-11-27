---
api_specs:
- filename: hooklayer-dev-openapi-generated.yml
  format: yaml
  label: hooklayer-dev API
  slug: hooklayer-dev-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hooklayer-dev/openapi/_ae-authored/hooklayer-dev-openapi-generated.yml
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
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://hooklayer.dev/llms.txt
    x-probed: https://hooklayer.dev
  train_ai:
    stance: conditional
    text: Scrape or aggregate Hooklayer responses to build a competing service, train a competing AI model, or resell the data outside of normal product use.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: hooklayer-dev
provenance_date: '2026-11-09'
provider_name: hooklayer-dev
provider_slug: hooklayer-dev
slug: hooklayer-dev-ai-preferences
source_date: '2026-11-09'
source_filename: hooklayer-dev-ai-preferences.yml
source_heading: AI Preferences
source_page: https://hooklayer.dev/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: hooklayer-dev\naid: hooklayer-dev\nurl: https://hooklayer.dev/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: Scrape or aggregate Hooklayer responses to build a competing service, train a competing AI model, or resell\n    the data outside of normal product use.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n\
  \  llms_txt_url: https://hooklayer.dev/llms.txt\n  x-probed: https://hooklayer.dev\n"
source_yaml_url: https://artifacts.apis.io/hooklayer-dev/ai-preferences/hooklayer-dev-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from hooklayer-dev's own page on 2026-11-09.
synthetic: false
tags:
- MCP
- Artificial Intelligence
- Video
- Marketing
- Analytics
- Content
---
