---
api_specs:
- filename: bitsound-com-releases-api-openapi.yml
  format: yaml
  label: Bitsound Releases API
  slug: bitsound-com-releases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitsound-com/openapi/bitsound-com-releases-api-openapi.yml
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
    llms_txt_url: https://bitsound.com/llms.txt
    x-probed: https://bitsound.com
  train_ai:
    stance: prohibited
    text: 'Not permitted are in particular: public performance, broadcasting, passing on or selling the files, uploading them to other platforms, using them in your own works and using them to train AI models.'
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Bitsound
provenance_date: '2026-11-09'
provider_name: Bitsound
provider_slug: bitsound-com
slug: bitsound-com-ai-preferences
source_date: '2026-11-09'
source_filename: bitsound-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://bitsound.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Bitsound\naid: bitsound-com\nurl: https://bitsound.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: 'Not permitted are in particular: public performance, broadcasting, passing on or selling the files, uploading\n    them to other platforms, using them in your own works and using them to train AI models.'\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n\
  \  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://bitsound.com/llms.txt\n  x-probed: https://bitsound.com\n"
source_yaml_url: https://artifacts.apis.io/bitsound-com/ai-preferences/bitsound-com-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from Bitsound's own page on 2026-11-09.
synthetic: false
tags:
- Company
---
