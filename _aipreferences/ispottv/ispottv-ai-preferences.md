---
api_specs:
- filename: ispottv-openapi-generated.yml
  format: yaml
  label: iSpot.tv API
  slug: ispottv-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ispottv/openapi/_ae-authored/ispottv-openapi-generated.yml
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
    llms_txt_url: null
    x-probed: https://www.ispot.tv
  train_ai:
    stance: unstated
    text: null
  train_genai:
    stance: prohibited
    text: User may not use the iSpot Site to aid in developing, training, re-training, fine-tuning, testing, improving, or enhancing products or services that use or incorporate generative artificial intelligence.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: iSpot.tv
provenance_date: '2026-11-09'
provider_name: iSpot.tv
provider_slug: ispottv
slug: ispottv-ai-preferences
source_date: '2026-11-09'
source_filename: ispottv-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.ispot.tv/hub/agreements/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: iSpot.tv\naid: ispottv\nurl: https://www.ispot.tv/hub/agreements/terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: prohibited\n  text: User may not use the iSpot Site to aid in developing, training, re-training, fine-tuning, testing, improving,\n    or enhancing products or services that use or incorporate generative artificial intelligence.\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header:\
  \ false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.ispot.tv\n"
source_yaml_url: https://artifacts.apis.io/ispottv/ai-preferences/ispottv-ai-preferences.yml
stated_fields:
- train_genai
summary_line: 1 quoted statement, read from iSpot.tv's own page on 2026-11-09.
synthetic: false
tags:
- Company
- TV Advertising
- Advertising Measurement
- Analytics
- Attribution
- Media
- Marketing
- Streaming
---
