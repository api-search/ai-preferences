---
api_specs:
- filename: clover-health-fhir-r4-formulary-api-api-openapi.yml
  format: yaml
  label: Clover Health Fhir R4 Formulary API
  slug: clover-health-fhir-r4-formulary-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clover-health/openapi/clover-health-fhir-r4-formulary-api-api-openapi.yml
- filename: clover-health-fhir-r4-providerdirectory-api-api-openapi.yml
  format: yaml
  label: Clover Health FHIR R4 ProviderDirectory API
  slug: clover-health-fhir-r4-providerdirectory-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clover-health/openapi/clover-health-fhir-r4-providerdirectory-api-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You specifically agree not to access, or attempt to access, the Service through any automated means (including, without limitation, through the use of scripts, bots, spiders or web crawlers).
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
    x-probed: https://www.cloverhealth.com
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
name: Clover Health
provenance_date: '2026-11-09'
provider_name: Clover Health
provider_slug: clover-health
slug: clover-health-ai-preferences
source_date: '2026-11-09'
source_filename: clover-health-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.cloverhealth.com/developers/termsofuse
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Clover Health\naid: clover-health\nurl: https://www.cloverhealth.com/developers/termsofuse\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: You specifically agree not to access, or attempt to access, the Service through any automated means (including,\n    without limitation, through the use of scripts, bots, spiders or web crawlers).\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n\
  \  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.cloverhealth.com\n"
source_yaml_url: https://artifacts.apis.io/clover-health/ai-preferences/clover-health-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Clover Health's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Healthcare
- Health Insurance
- Medicare Advantage
- FHIR
- Interoperability
- Provider Directory
- Formulary
- Patient Access
- Payers
---
