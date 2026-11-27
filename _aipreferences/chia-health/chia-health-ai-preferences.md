---
api_specs:
- filename: chia-health-catalog-api-openapi.yml
  format: yaml
  label: Chia Health Catalog API
  slug: chia-health-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chia-health/openapi/chia-health-catalog-api-openapi.yml
- filename: chia-health-handoff-sessions-api-openapi.yml
  format: yaml
  label: Chia Health Handoff sessions API
  slug: chia-health-handoff-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chia-health/openapi/chia-health-handoff-sessions-api-openapi.yml
- filename: chia-health-settlements-api-openapi.yml
  format: yaml
  label: Chia Health Settlements API
  slug: chia-health-settlements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chia-health/openapi/chia-health-settlements-api-openapi.yml
- filename: chia-health-webhook-tests-api-openapi.yml
  format: yaml
  label: Chia Health Webhook tests API
  slug: chia-health-webhook-tests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chia-health/openapi/chia-health-webhook-tests-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use any robot, spider, scraper, or other automated means to access the Services for any purpose without our express prior written permission or bypass our robot exclusion headers or other measures we may use to prevent or restrict access to the Services.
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
    llms_txt_url: https://chia.health/llms.txt
    x-probed: https://chia.health
  train_ai:
    stance: conditional
    text: We will not use your identifiable information or medical records to train AI models without your separate, explicit consent.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Chia Health
provenance_date: '2026-11-09'
provider_name: Chia Health
provider_slug: chia-health
slug: chia-health-ai-preferences
source_date: '2026-11-09'
source_filename: chia-health-ai-preferences.yml
source_heading: AI Preferences
source_page: https://chia.health/legal/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Chia Health\naid: chia-health\nurl: https://chia.health/legal/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: We will not use your identifiable information or medical records to train AI models without your separate,\n    explicit consent.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use any robot, spider, scraper, or other automated means to access the Services for any purpose without\n    our express prior written permission or bypass\
  \ our robot exclusion headers or other measures we may use to prevent\n    or restrict access to the Services.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://chia.health/llms.txt\n  x-probed: https://chia.health\n"
source_yaml_url: https://artifacts.apis.io/chia-health/ai-preferences/chia-health-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Chia Health's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Telehealth
- Healthcare
- Peptides
- GLP-1
- Weight Loss
- Partner API
- MCP
---
