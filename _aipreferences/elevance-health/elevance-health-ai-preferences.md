---
api_specs:
- filename: elevance-health-claims-api-openapi.yml
  format: yaml
  label: Elevance Health Claims API
  slug: elevance-health-claims-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elevance-health/openapi/elevance-health-claims-api-openapi.yml
- filename: elevance-health-conformance-api-openapi.yml
  format: yaml
  label: Elevance Health Conformance API
  slug: elevance-health-conformance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elevance-health/openapi/elevance-health-conformance-api-openapi.yml
- filename: elevance-health-coverage-api-openapi.yml
  format: yaml
  label: Elevance Health Coverage API
  slug: elevance-health-coverage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elevance-health/openapi/elevance-health-coverage-api-openapi.yml
- filename: elevance-health-patient-api-openapi.yml
  format: yaml
  label: Elevance Health Patient API
  slug: elevance-health-patient-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elevance-health/openapi/elevance-health-patient-api-openapi.yml
- filename: elevance-health-provider-directory-api-openapi.yml
  format: yaml
  label: Elevance Health Provider Directory API
  slug: elevance-health-provider-directory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elevance-health/openapi/elevance-health-provider-directory-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: access or use any Application through an artificial intelligence enabled system, agent, bot, or other automated means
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
    x-probed: https://www.elevancehealth.com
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
name: Elevance Health
provenance_date: '2026-11-09'
provider_name: Elevance Health
provider_slug: elevance-health
slug: elevance-health-ai-preferences
source_date: '2026-11-09'
source_filename: elevance-health-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.anthem.com/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Elevance Health\naid: elevance-health\nurl: https://www.anthem.com/terms-of-use\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: access or use any Application through an artificial intelligence enabled system, agent, bot, or other automated\n    means\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url:\
  \ null\n  x-probed: https://www.elevancehealth.com\n"
source_yaml_url: https://artifacts.apis.io/elevance-health/ai-preferences/elevance-health-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Elevance Health's own page on 2026-11-09.
synthetic: false
tags:
- Fortune 500
- Healthcare
- Health Insurance
- FHIR
- Interoperability
- CMS Interoperability
- SMART on FHIR
- Da Vinci PDEX
- CARIN Blue Button
- Payers
- Provider Directory
- Formulary
- HL7
---
