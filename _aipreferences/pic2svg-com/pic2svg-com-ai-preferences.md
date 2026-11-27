---
api_specs:
- filename: pic2svg-com-trace-api-openapi.yml
  format: yaml
  label: pic2svg Trace API
  slug: pic2svg-com-trace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pic2svg-com/openapi/pic2svg-com-trace-api-openapi.yml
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
    content_signals: true
    llms_txt_url: https://pic2svg.com/llms.txt
    x-probed: https://pic2svg.com
  train_ai:
    stance: prohibited
    text: We do not claim ownership of your images or outputs and we do not use them to train machine-learning models.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: pic2svg
provenance_date: '2026-11-10'
provider_name: pic2svg
provider_slug: pic2svg-com
slug: pic2svg-com-ai-preferences
source_date: '2026-11-10'
source_filename: pic2svg-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://pic2svg.com/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: pic2svg\naid: pic2svg-com\nurl: https://pic2svg.com/terms/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We do not claim ownership of your images or outputs and we do not use them to train machine-learning models.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://pic2svg.com/llms.txt\n  x-probed:\
  \ https://pic2svg.com\n"
source_yaml_url: https://artifacts.apis.io/pic2svg-com/ai-preferences/pic2svg-com-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from pic2svg's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Image Conversion
- SVG
- Design Tools
---
