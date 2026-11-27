---
api_specs:
- filename: jsonpad-io-openapi-generated.yml
  format: yaml
  label: jsonpad-io API
  slug: jsonpad-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jsonpad-io/openapi/_ae-authored/jsonpad-io-openapi-generated.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Engage in any automated use of the system, such as using scripts to send comments or messages, or using any data mining, robots, or similar data gathering and extraction tools.
  agent_onboarding:
    stance: prohibited
    text: creating user accounts by automated means or under false pretences.
  agent_purchases:
    stance: prohibited
    text: Use a buying agent or purchasing agent to make purchases on the Services.
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://jsonpad.io/llms.txt
    x-probed: https://jsonpad.io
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
name: jsonpad-io
provenance_date: '2026-11-09'
provider_name: jsonpad-io
provider_slug: jsonpad-io
slug: jsonpad-io-ai-preferences
source_date: '2026-11-09'
source_filename: jsonpad-io-ai-preferences.yml
source_heading: AI Preferences
source_page: https://jsonpad.io/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: jsonpad-io\naid: jsonpad-io\nurl: https://jsonpad.io/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: creating user accounts by automated means or under false pretences.\nagent_actions:\n  stance: prohibited\n  text: Engage in any automated use of the system, such as using scripts to send comments or messages, or using\n    any data mining, robots, or similar data gathering and extraction tools.\nagent_purchases:\n  stance: prohibited\n  text:\
  \ Use a buying agent or purchasing agent to make purchases on the Services.\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://jsonpad.io/llms.txt\n  x-probed: https://jsonpad.io\n"
source_yaml_url: https://artifacts.apis.io/jsonpad-io/ai-preferences/jsonpad-io-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
- agent_purchases
summary_line: 3 quoted statements, read from jsonpad-io's own page on 2026-11-09.
synthetic: false
tags:
- JSON Storage
- REST API
- No-Code Backend
- Real-time Updates
- Versioning
---
