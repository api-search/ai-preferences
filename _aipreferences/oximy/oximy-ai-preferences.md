---
api_specs:
- filename: oximy-init-api-openapi.yml
  format: yaml
  label: Oximy Init API
  slug: oximy-init-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oximy/openapi/oximy-init-api-openapi.yml
- filename: oximy-policy-api-openapi.yml
  format: yaml
  label: Oximy Policy API
  slug: oximy-policy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oximy/openapi/oximy-policy-api-openapi.yml
- filename: oximy-telemetry-api-openapi.yml
  format: yaml
  label: Oximy Telemetry API
  slug: oximy-telemetry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oximy/openapi/oximy-telemetry-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Engage in any automated use of the system, such as using scripts to send comments or messages, or using any data mining, robots, or similar data gathering and extraction tools.
  agent_onboarding:
    stance: prohibited
    text: creating user accounts by automated means or under false pretenses.
  agent_purchases:
    stance: prohibited
    text: Use a buying agent or purchasing agent to make purchases on the Services.
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: https://oximy.com/llms.txt
    x-probed: https://oximy.com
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
name: Oximy
provenance_date: '2026-11-10'
provider_name: Oximy
provider_slug: oximy
slug: oximy-ai-preferences
source_date: '2026-11-10'
source_filename: oximy-ai-preferences.yml
source_heading: AI Preferences
source_page: https://oximy.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Oximy\naid: oximy\nurl: https://oximy.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: creating user accounts by automated means or under false pretenses.\nagent_actions:\n  stance: prohibited\n  text: Engage in any automated use of the system, such as using scripts to send comments or messages, or using\n    any data mining, robots, or similar data gathering and extraction tools.\nagent_purchases:\n  stance: prohibited\n  text: Use a\
  \ buying agent or purchasing agent to make purchases on the Services.\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://oximy.com/llms.txt\n  x-probed: https://oximy.com\n"
source_yaml_url: https://artifacts.apis.io/oximy/ai-preferences/oximy-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
- agent_purchases
summary_line: 3 quoted statements, read from Oximy's own page on 2026-11-10.
synthetic: false
tags:
- Company
- AI Governance
- LLM Observability
- AI Adoption
- Telemetry
- Policy Enforcement
- Artificial Intelligence
- Developer Tools
---
