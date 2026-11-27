---
api_specs:
- filename: aidata-stream-openapi-generated.yml
  format: yaml
  label: aidata-stream API
  slug: aidata-stream-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aidata-stream/openapi/_ae-authored/aidata-stream-openapi-generated.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use automated systems to abuse the Service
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
    llms_txt_url: https://aidata.stream/llms.txt
    x-probed: https://aidata.stream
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
name: aidata-stream
provenance_date: '2026-11-09'
provider_name: aidata-stream
provider_slug: aidata-stream
slug: aidata-stream-ai-preferences
source_date: '2026-11-09'
source_filename: aidata-stream-ai-preferences.yml
source_heading: AI Preferences
source_page: https://aidata.stream/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: aidata-stream\naid: aidata-stream\nurl: https://aidata.stream/terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use automated systems to abuse the Service\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://aidata.stream/llms.txt\n  x-probed: https://aidata.stream\n"
source_yaml_url: https://artifacts.apis.io/aidata-stream/ai-preferences/aidata-stream-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from aidata-stream's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Analytics
- SEO
- Marketing
- Data
---
