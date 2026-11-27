---
api_specs:
- filename: toneperfect-assessment-api-openapi.yml
  format: yaml
  label: TonePerfect (Pronunciation Assessment API) Assessment API
  slug: toneperfect-assessment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toneperfect/openapi/toneperfect-assessment-api-openapi.yml
- filename: toneperfect-capabilities-api-openapi.yml
  format: yaml
  label: TonePerfect (Pronunciation Assessment API) Capabilities API
  slug: toneperfect-capabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toneperfect/openapi/toneperfect-capabilities-api-openapi.yml
- filename: toneperfect-utilities-api-openapi.yml
  format: yaml
  label: TonePerfect (Pronunciation Assessment API) Utilities API
  slug: toneperfect-utilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toneperfect/openapi/toneperfect-utilities-api-openapi.yml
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
    llms_txt_url: https://api.toneperfect.app/llms.txt
    x-probed: https://api.toneperfect.app
  train_ai:
    stance: prohibited
    text: API audio is not stored and is not used to train models.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: TonePerfect (Pronunciation Assessment API)
provenance_date: '2026-11-10'
provider_name: TonePerfect (Pronunciation Assessment API)
provider_slug: toneperfect
slug: toneperfect-ai-preferences
source_date: '2026-11-10'
source_filename: toneperfect-ai-preferences.yml
source_heading: AI Preferences
source_page: https://api.toneperfect.app/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: TonePerfect (Pronunciation Assessment API)\naid: toneperfect\nurl: https://api.toneperfect.app/terms/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: API audio is not stored and is not used to train models.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://api.toneperfect.app/llms.txt\n  x-probed:\
  \ https://api.toneperfect.app\n"
source_yaml_url: https://artifacts.apis.io/toneperfect/ai-preferences/toneperfect-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from TonePerfect (Pronunciation Assessment API)'s own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Speech
- Language Learning
- Pronunciation
---
