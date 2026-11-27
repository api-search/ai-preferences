---
api_specs:
- filename: briq-cloud-v1-openapi.json
  format: json
  label: briq API V1 API
  slug: briq-api-v1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/briq-cloud/openapi/_original/briq-cloud-v1-openapi.json
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: allowed
    text: briq runs container images as isolated microVMs on your instruction, or on the instruction of an agent holding your API key or connected by you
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
    llms_txt_url: https://briq.cloud/llms.txt
    x-probed: https://briq.cloud
  train_ai:
    stance: prohibited
    text: We do not claim rights over it, train anything on it, or look at it, except at your request for support or where abuse or the law requires.
  train_genai:
    stance: prohibited
    text: We do not claim rights over it, train anything on it, or look at it, except at your request for support or where abuse or the law requires.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: briq
provenance_date: '2026-11-09'
provider_name: briq
provider_slug: briq-cloud
slug: briq-cloud-ai-preferences
source_date: '2026-11-09'
source_filename: briq-cloud-ai-preferences.yml
source_heading: AI Preferences
source_page: https://briq.cloud/legal/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: briq\naid: briq-cloud\nurl: https://briq.cloud/legal/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We do not claim rights over it, train anything on it, or look at it, except at your request for support\n    or where abuse or the law requires.\ntrain_genai:\n  stance: prohibited\n  text: We do not claim rights over it, train anything on it, or look at it, except at your request for support\n    or where abuse or the law requires.\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: allowed\n  text: briq runs\
  \ container images as isolated microVMs on your instruction, or on the instruction of an agent holding\n    your API key or connected by you\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://briq.cloud/llms.txt\n  x-probed: https://briq.cloud\n"
source_yaml_url: https://artifacts.apis.io/briq-cloud/ai-preferences/briq-cloud-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_actions
summary_line: 3 quoted statements, read from briq's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Cloud
- Sandbox
- Database
- Platform
- Company
---
