---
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
    x-probed: https://bootify.io
  train_ai:
    stance: conditional
    text: The Customer must not use multiple variants of the generated source code to train an artificial intelligence system for the purpose of creating an alternative to the Bootify Builder or another substantially similar competing service.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Bootify
provenance_date: '2026-11-09'
provider_name: Bootify
provider_slug: bootify-io
slug: bootify-io-ai-preferences
source_date: '2026-11-09'
source_filename: bootify-io-ai-preferences.yml
source_heading: AI Preferences
source_page: https://bootify.io/terms.html
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Bootify\naid: bootify-io\nurl: https://bootify.io/terms.html\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: The Customer must not use multiple variants of the generated source code to train an artificial intelligence\n    system for the purpose of creating an alternative to the Bootify Builder or another substantially similar competing\n    service.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text:\
  \ null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://bootify.io\n"
source_yaml_url: https://artifacts.apis.io/bootify-io/ai-preferences/bootify-io-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from Bootify's own page on 2026-11-09.
synthetic: false
tags:
- Spring Boot
- Code Generation
- API Generation
- Database Design
- Frontend Integration
---
