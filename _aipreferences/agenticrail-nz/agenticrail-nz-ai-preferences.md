---
api_specs:
- filename: agenticrail-nz-enforcement-api-openapi.yml
  format: yaml
  label: AgenticRail Enforcement API
  slug: agenticrail-nz-enforcement-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agenticrail-nz/openapi/agenticrail-nz-enforcement-api-openapi.yml
- filename: agenticrail-nz-evidence-api-openapi.yml
  format: yaml
  label: AgenticRail Evidence API
  slug: agenticrail-nz-evidence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agenticrail-nz/openapi/agenticrail-nz-evidence-api-openapi.yml
- filename: agenticrail-nz-operational-api-openapi.yml
  format: yaml
  label: AgenticRail Operational API
  slug: agenticrail-nz-operational-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agenticrail-nz/openapi/agenticrail-nz-operational-api-openapi.yml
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
    ai_txt_url: https://agenticrail.nz/.well-known/ai.txt
    aipref_header: false
    content_signals: true
    llms_txt_url: https://agenticrail.nz/llms.txt
    x-probed: https://agenticrail.nz
  train_ai:
    stance: prohibited
    text: AgenticRail does not use Client data to train any model, and operates no model of any kind.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: AgenticRail
provenance_date: '2026-11-09'
provider_name: AgenticRail
provider_slug: agenticrail-nz
slug: agenticrail-nz-ai-preferences
source_date: '2026-11-09'
source_filename: agenticrail-nz-ai-preferences.yml
source_heading: AI Preferences
source_page: https://agenticrail.nz/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: AgenticRail\naid: agenticrail-nz\nurl: https://agenticrail.nz/terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: AgenticRail does not use Client data to train any model, and operates no model of any kind.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: https://agenticrail.nz/.well-known/ai.txt\n  llms_txt_url: https://agenticrail.nz/llms.txt\n\
  \  x-probed: https://agenticrail.nz\n"
source_yaml_url: https://artifacts.apis.io/agenticrail-nz/ai-preferences/agenticrail-nz-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from AgenticRail's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Automation
- Sequence Enforcement
- Cryptographic Receipts
- Compliance
---
