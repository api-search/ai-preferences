---
api_specs:
- filename: core-think-openapi-generated.yml
  format: yaml
  label: Core Think API
  slug: core-think-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/core-think/openapi/_ae-authored/core-think-openapi-generated.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: using bots to access, reverse engineering, or decompiling our Service.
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
    aipref_header: null
    content_signals: null
    llms_txt_url: null
    x-probed: https://corethink.ai
  train_ai:
    stance: conditional
    text: you can select whether or not you want us to use your User Content to improve our products and services and train our models via your account settings.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Core Think
provenance_date: '2026-11-09'
provider_name: Core Think
provider_slug: core-think
slug: core-think-ai-preferences
source_date: '2026-11-09'
source_filename: core-think-ai-preferences.yml
source_heading: AI Preferences
source_page: https://corethink.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Core Think\naid: core-think\nurl: https://corethink.ai/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: you can select whether or not you want us to use your User Content to improve our products and services\n    and train our models via your account settings.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: using bots to access, reverse engineering, or decompiling our Service.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n\
  \  aipref_header: null\n  content_signals: null\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://corethink.ai\n"
source_yaml_url: https://artifacts.apis.io/core-think/ai-preferences/core-think-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Core Think's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Neurosymbolic
- Platform
- Machine Learning
---
