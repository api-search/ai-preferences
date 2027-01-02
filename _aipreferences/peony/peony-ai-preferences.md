---
api_specs:
- filename: peony-openapi-generated.yml
  format: yaml
  label: Peony API
  slug: peony-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peony/openapi/_ae-authored/peony-openapi-generated.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Customer agrees not to access the Services by any means other than through the interface that is provided by Peony for accessing the Services
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: Some Services include AI-enabled capabilities (e.g., search, summarization, extraction, Q&A, analytics) over Customer Data.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: https://www.peony.ink/llms.txt
    x-probed: https://www.peony.ink
  train_ai:
    stance: conditional
    text: 'use such data for any of the following purposes: internal research and development; development of tools, methodologies, algorithms and processes; machine learning;'
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Peony
provenance_date: '2026-11-10'
provider_name: Peony
provider_slug: peony
slug: peony-ai-preferences
source_date: '2026-11-10'
source_filename: peony-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.peony.ink/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Peony\naid: peony\nurl: https://www.peony.ink/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: 'use such data for any of the following purposes: internal research and development; development of tools,\n    methodologies, algorithms and processes; machine learning;'\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Some Services include AI-enabled capabilities (e.g., search, summarization, extraction, Q&A, analytics)\n    over Customer Data.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Customer\
  \ agrees not to access the Services by any means other than through the interface that is provided\n    by Peony for accessing the Services\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://www.peony.ink/llms.txt\n  x-probed: https://www.peony.ink\n"
source_yaml_url: https://artifacts.apis.io/peony/ai-preferences/peony-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Peony's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Virtual Data Room
- Document Sharing
- Due Diligence
- Mergers and Acquisitions
- Document Security
- E-Signature
- Software-as-a-Service
---
