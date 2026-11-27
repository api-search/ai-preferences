---
api_specs:
- filename: billdog-io-openapi-generated.yml
  format: yaml
  label: BillDog API
  slug: billdog-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/billdog-io/openapi/_ae-authored/billdog-io-openapi-generated.yml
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
    text: Tools utilizing generative AI (e.g. Gemini, Anthropic) process event logs or survey results on an opt-in basis.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://billdog.io/llms.txt
    x-probed: https://billdog.io
  train_ai:
    stance: unstated
    text: null
  train_genai:
    stance: prohibited
    text: customer data processed by these models is isolated, not stored by AI providers, and never used to train LLM models
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: BillDog
provenance_date: '2026-11-09'
provider_name: BillDog
provider_slug: billdog-io
slug: billdog-io-ai-preferences
source_date: '2026-11-09'
source_filename: billdog-io-ai-preferences.yml
source_heading: AI Preferences
source_page: https://billdog.io/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: BillDog\naid: billdog-io\nurl: https://billdog.io/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: prohibited\n  text: customer data processed by these models is isolated, not stored by AI providers, and never used to train\n    LLM models\nai_use:\n  stance: conditional\n  text: Tools utilizing generative AI (e.g. Gemini, Anthropic) process event logs or survey results on an opt-in\n    basis.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n\
  \  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://billdog.io/llms.txt\n  x-probed: https://billdog.io\n"
source_yaml_url: https://artifacts.apis.io/billdog-io/ai-preferences/billdog-io-ai-preferences.yml
stated_fields:
- train_genai
- ai_use
summary_line: 2 quoted statements, read from BillDog's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Analytics
- Monetization
- Software-as-a-Service
- Platform
- Company
---
