---
api_specs:
- filename: medblocks-certificates-api-openapi.yml
  format: yaml
  label: Medblocks Certificates API
  slug: medblocks-certificates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/medblocks/openapi/medblocks-certificates-api-openapi.yml
- filename: medblocks-connections-api-openapi.yml
  format: yaml
  label: Medblocks Connections API
  slug: medblocks-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/medblocks/openapi/medblocks-connections-api-openapi.yml
- filename: medblocks-events-api-openapi.yml
  format: yaml
  label: Medblocks Events API
  slug: medblocks-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/medblocks/openapi/medblocks-events-api-openapi.yml
- filename: medblocks-feeds-api-openapi.yml
  format: yaml
  label: Medblocks Feeds API
  slug: medblocks-feeds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/medblocks/openapi/medblocks-feeds-api-openapi.yml
- filename: medblocks-health-api-openapi.yml
  format: yaml
  label: Medblocks Health API
  slug: medblocks-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/medblocks/openapi/medblocks-health-api-openapi.yml
- filename: medblocks-launch-contexts-api-openapi.yml
  format: yaml
  label: Medblocks Launch Contexts API
  slug: medblocks-launch-contexts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/medblocks/openapi/medblocks-launch-contexts-api-openapi.yml
- filename: medblocks-patient-sessions-api-openapi.yml
  format: yaml
  label: Medblocks Patient Sessions API
  slug: medblocks-patient-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/medblocks/openapi/medblocks-patient-sessions-api-openapi.yml
- filename: medblocks-patients-api-openapi.yml
  format: yaml
  label: Medblocks Patients API
  slug: medblocks-patients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/medblocks/openapi/medblocks-patients-api-openapi.yml
- filename: medblocks-webhooks-api-openapi.yml
  format: yaml
  label: Medblocks Webhooks API
  slug: medblocks-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/medblocks/openapi/medblocks-webhooks-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use automated systems (robots, scripts, scrapers).
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: prohibited
    text: Use buying or purchasing agents.
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: https://medblocks.com/llms.txt
    x-probed: https://medblocks.com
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
name: Medblocks
provenance_date: '2026-11-10'
provider_name: Medblocks
provider_slug: medblocks
slug: medblocks-ai-preferences
source_date: '2026-11-10'
source_filename: medblocks-ai-preferences.yml
source_heading: AI Preferences
source_page: https://medblocks.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Medblocks\naid: medblocks\nurl: https://medblocks.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use automated systems (robots, scripts, scrapers).\nagent_purchases:\n  stance: prohibited\n  text: Use buying or purchasing agents.\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://medblocks.com/llms.txt\n  x-probed: https://medblocks.com\n"
source_yaml_url: https://artifacts.apis.io/medblocks/ai-preferences/medblocks-ai-preferences.yml
stated_fields:
- agent_actions
- agent_purchases
summary_line: 2 quoted statements, read from Medblocks's own page on 2026-11-10.
synthetic: false
tags:
- Health
- Healthcare
- FHIR
- openEHR
- Interoperability
- Electronic Health Records
- Patient Access
- Health Data
- SMART on FHIR
- Webhook
- MCP
- Company
---
