---
api_specs:
- filename: remem-me-access-api-openapi.yml
  format: yaml
  label: remem-me Access API
  slug: remem-me-access-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/remem-me/openapi/remem-me-access-api-openapi.yml
- filename: remem-me-collections-api-openapi.yml
  format: yaml
  label: remem-me Collections API
  slug: remem-me-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/remem-me/openapi/remem-me-collections-api-openapi.yml
- filename: remem-me-replication-api-openapi.yml
  format: yaml
  label: remem-me Replication API
  slug: remem-me-replication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/remem-me/openapi/remem-me-replication-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: 'The assistant then acts in your user access on your instructions: it can read, add, change and delete your verses and the collections you publish.'
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: You can connect Remember Me to an AI assistant such as Claude, ChatGPT or Grok (see Connect an AI Assistant).
  signals:
    ai_txt_url: null
    aipref_header: null
    content_signals: null
    llms_txt_url: null
    x-probed: https://remem.me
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
name: remem-me
provenance_date: '2026-11-10'
provider_name: remem-me
provider_slug: remem-me
slug: remem-me-ai-preferences
source_date: '2026-11-10'
source_filename: remem-me-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.remem.me/docs/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: remem-me\naid: remem-me\nurl: https://www.remem.me/docs/terms/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: You can connect Remember Me to an AI assistant such as Claude, ChatGPT or Grok (see Connect an AI Assistant).\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: 'The assistant then acts in your user access on your instructions: it can read, add, change and delete your\n    verses and the collections you publish.'\nagent_purchases:\n  stance:\
  \ unstated\n  text: null\nsignals:\n  aipref_header: null\n  content_signals: null\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://remem.me\n"
source_yaml_url: https://artifacts.apis.io/remem-me/ai-preferences/remem-me-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from remem-me's own page on 2026-11-10.
synthetic: false
tags:
- Bible
- Memory
- Non-Profit
- Education
- Mobile App
- Open Source
---
