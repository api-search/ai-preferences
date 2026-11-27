---
api_specs:
- filename: norekey-api-openapi.json
  format: json
  label: NoRekey API API
  slug: norekey-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/norekey/openapi/_original/norekey-api-openapi.json
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: probe, overload, scrape or otherwise interfere with the service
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
    llms_txt_url: https://norekey.com/llms.txt
    x-probed: https://norekey.com
  train_ai:
    stance: prohibited
    text: We never use your documents to train AI models
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: NoRekey
provenance_date: '2026-11-10'
provider_name: NoRekey
provider_slug: norekey
slug: norekey-ai-preferences
source_date: '2026-11-10'
source_filename: norekey-ai-preferences.yml
source_heading: AI Preferences
source_page: https://norekey.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: NoRekey\naid: norekey\nurl: https://norekey.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We never use your documents to train AI models\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: probe, overload, scrape or otherwise interfere with the service\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://norekey.com/llms.txt\n  x-probed:\
  \ https://norekey.com\n"
source_yaml_url: https://artifacts.apis.io/norekey/ai-preferences/norekey-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from NoRekey's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Fintech
- Data Conversion
- Software-as-a-Service
- Banking
---
