---
api_specs:
- filename: athelas-auth-api-openapi.yml
  format: yaml
  label: Athelas Auth API
  slug: athelas-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/athelas/openapi/athelas-auth-api-openapi.yml
- filename: athelas-patients-api-openapi.yml
  format: yaml
  label: Athelas Patients API
  slug: athelas-patients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/athelas/openapi/athelas-patients-api-openapi.yml
- filename: athelas-prescribers-api-openapi.yml
  format: yaml
  label: Athelas Prescribers API
  slug: athelas-prescribers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/athelas/openapi/athelas-prescribers-api-openapi.yml
- filename: athelas-sites-api-openapi.yml
  format: yaml
  label: Athelas Sites API
  slug: athelas-sites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/athelas/openapi/athelas-sites-api-openapi.yml
- filename: athelas-test-types-api-openapi.yml
  format: yaml
  label: Athelas Test Types API
  slug: athelas-test-types-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/athelas/openapi/athelas-test-types-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use or attempt to use any manual process, engine, software, tool, agent, or other device or mechanism (including without limitation browsers, spiders, robots, avatars, or intelligent agents) to harvest, monitor, or otherwise collect information from the Platform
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
    x-probed: https://athelas.com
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
name: Athelas
provenance_date: '2026-11-09'
provider_name: Athelas
provider_slug: athelas
slug: athelas-ai-preferences
source_date: '2026-11-09'
source_filename: athelas-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.athelas.com/legal/general-terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Athelas\naid: athelas\nurl: https://www.athelas.com/legal/general-terms-of-use\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use or attempt to use any manual process, engine, software, tool, agent, or other device or mechanism (including\n    without limitation browsers, spiders, robots, avatars, or intelligent agents) to harvest, monitor, or otherwise\n    collect information from the Platform\n\
  agent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://athelas.com\n"
source_yaml_url: https://artifacts.apis.io/athelas/ai-preferences/athelas-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Athelas's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Healthcare
- Remote Patient Monitoring
- Electronic Health Records
- FHIR
- Revenue Cycle Management
- Medical Devices
- SMART on FHIR
- Interoperability
- Artificial Intelligence
---
