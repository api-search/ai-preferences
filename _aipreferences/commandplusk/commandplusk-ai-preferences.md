---
api_specs:
- filename: commandplusk-cmdk-api-openapi.yml
  format: yaml
  label: CMD+K Cmdk API
  slug: commandplusk-cmdk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/commandplusk/openapi/commandplusk-cmdk-api-openapi.yml
- filename: commandplusk-models-api-openapi.yml
  format: yaml
  label: CMD+K Models API
  slug: commandplusk-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/commandplusk/openapi/commandplusk-models-api-openapi.yml
- filename: commandplusk-public-api-openapi.yml
  format: yaml
  label: CMD+K Public API
  slug: commandplusk-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/commandplusk/openapi/commandplusk-public-api-openapi.yml
claim_count: 2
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
    stance: conditional
    text: You give us permission to process it only as needed to run the service (for example, sending conversation context to AI model providers to generate responses).
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: https://commandplusk.com/llms.txt
    x-probed: https://commandplusk.com
  train_ai:
    stance: prohibited
    text: We don’t use your content to train our own models.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: CMD+K
provenance_date: '2026-11-09'
provider_name: CMD+K
provider_slug: commandplusk
slug: commandplusk-ai-preferences
source_date: '2026-11-09'
source_filename: commandplusk-ai-preferences.yml
source_heading: AI Preferences
source_page: https://commandplusk.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: CMD+K\naid: commandplusk\nurl: https://commandplusk.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We don’t use your content to train our own models.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: You give us permission to process it only as needed to run the service (for example, sending conversation\n    context to AI model providers to generate responses).\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header:\
  \ false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://commandplusk.com/llms.txt\n  x-probed: https://commandplusk.com\n"
source_yaml_url: https://artifacts.apis.io/commandplusk/ai-preferences/commandplusk-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
summary_line: 2 quoted statements, read from CMD+K's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Assistant
- Platform
- Software-as-a-Service
- Developers
---
