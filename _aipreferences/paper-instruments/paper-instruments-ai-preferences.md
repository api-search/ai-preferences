---
api_specs:
- filename: paper-instruments-openapi-generated.yml
  format: yaml
  label: Paper Instruments API
  slug: paper-instruments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paper-instruments/openapi/_ae-authored/paper-instruments-openapi-generated.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: On your instructions, Feather may read, create, modify, move, and delete files on your computer, run commands, browse the web, and access and act in Connected Accounts
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: We may permit our service providers, including AI model providers, to exercise this license on our behalf.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://paperinstruments.com
  train_ai:
    stance: conditional
    text: Paper Instruments will use your Content for Model Training only if you opt in.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Paper Instruments
provenance_date: '2026-11-10'
provider_name: Paper Instruments
provider_slug: paper-instruments
slug: paper-instruments-ai-preferences
source_date: '2026-11-10'
source_filename: paper-instruments-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.paperinstruments.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Paper Instruments\naid: paper-instruments\nurl: https://www.paperinstruments.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: Paper Instruments will use your Content for Model Training only if you opt in.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: We may permit our service providers, including AI model providers, to exercise this license on our behalf.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: On your instructions, Feather may read, create, modify, move, and delete files on\
  \ your computer, run commands,\n    browse the web, and access and act in Connected Accounts\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://paperinstruments.com\n"
source_yaml_url: https://artifacts.apis.io/paper-instruments/ai-preferences/paper-instruments-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Paper Instruments's own page on 2026-11-10.
synthetic: false
tags:
- Artificial Intelligence
- Open Source
- Finance
- Consulting
- Law
---
