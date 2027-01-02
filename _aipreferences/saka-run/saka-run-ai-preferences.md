---
api_specs:
- filename: saka-run-account-api-openapi.yml
  format: yaml
  label: saka-run Account API
  slug: saka-run-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saka-run/openapi/saka-run-account-api-openapi.yml
- filename: saka-run-data-api-openapi.yml
  format: yaml
  label: saka-run Data API
  slug: saka-run-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saka-run/openapi/saka-run-data-api-openapi.yml
- filename: saka-run-sandbox-api-openapi.yml
  format: yaml
  label: saka-run Sandbox API
  slug: saka-run-sandbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saka-run/openapi/saka-run-sandbox-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Protect your sign-in and authorize only trusted clients.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: conditional
    text: Agent spending starts disabled. Enabling it allows connected agents to purchase against your available balance, subject to each request’s maximum cost.
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://saka.run/llms.txt
    x-probed: https://saka.run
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
name: saka-run
provenance_date: '2026-11-10'
provider_name: saka-run
provider_slug: saka-run
slug: saka-run-ai-preferences
source_date: '2026-11-10'
source_filename: saka-run-ai-preferences.yml
source_heading: AI Preferences
source_page: https://saka.run/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: saka-run\naid: saka-run\nurl: https://saka.run/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Protect your sign-in and authorize only trusted clients.\nagent_purchases:\n  stance: conditional\n  text: Agent spending starts disabled. Enabling it allows connected agents to purchase against your available balance,\n    subject to each request’s maximum cost.\nsignals:\n  aipref_header: false\n\
  \  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://saka.run/llms.txt\n  x-probed: https://saka.run\n"
source_yaml_url: https://artifacts.apis.io/saka-run/ai-preferences/saka-run-ai-preferences.yml
stated_fields:
- agent_actions
- agent_purchases
summary_line: 2 quoted statements, read from saka-run's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Data
- Prospecting
- Marketing
- Software-as-a-Service
---
