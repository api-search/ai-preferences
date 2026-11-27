---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You may not access any Services or Software if you are a direct competitor to Parrot or monitor or evaluate the functionality, performance, or availability of the Parrot Services for any competitive purposes.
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
    x-probed: https://parrot.us
  train_ai:
    stance: allowed
    text: Inputs (as well as the remainder of Customer Data) and Outputs may be used by Parrot to train, develop, enhance, evolve and improve its (and its affiliates’) AI or Generative AI models, algorithms and related technology
  train_genai:
    stance: allowed
    text: Inputs (as well as the remainder of Customer Data) and Outputs may be used by Parrot to train, develop, enhance, evolve and improve its (and its affiliates’) AI or Generative AI models, algorithms and related technology
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Parrot
provenance_date: '2026-11-10'
provider_name: Parrot
provider_slug: parrot
slug: parrot-ai-preferences
source_date: '2026-11-10'
source_filename: parrot-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.parrot.us/agreements/terms-and-conditions-01-15-2025
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Parrot\naid: parrot\nurl: https://www.parrot.us/agreements/terms-and-conditions-01-15-2025\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: allowed\n  text: Inputs (as well as the remainder of Customer Data) and Outputs may be used by Parrot to train, develop,\n    enhance, evolve and improve its (and its affiliates’) AI or Generative AI models, algorithms and related technology\ntrain_genai:\n  stance: allowed\n  text: Inputs (as well as the remainder of Customer Data) and Outputs may be used by Parrot to train, develop,\n    enhance, evolve and improve its (and its affiliates’) AI or Generative AI models,\
  \ algorithms and related technology\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: You may not access any Services or Software if you are a direct competitor to Parrot or monitor or evaluate\n    the functionality, performance, or availability of the Parrot Services for any competitive purposes.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://parrot.us\n"
source_yaml_url: https://artifacts.apis.io/parrot/ai-preferences/parrot-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_actions
summary_line: 3 quoted statements, read from Parrot's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Legal Tech
- Court Reporting
- Deposition
- Transcription
- Insurance
- Medical Records
- Litigation
---
