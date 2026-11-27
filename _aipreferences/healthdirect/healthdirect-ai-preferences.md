---
api_specs:
- filename: nhsd-developers-portal.postman_collection.json
  format: json
  label: NHSD FHIR API
  slug: nhsd-fhir-api
  spec_type: Postman
  url: https://artifacts.apis.io/healthdirect/collections/nhsd-developers-portal.postman_collection.json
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
    stance: conditional
    text: 'Where you access Healthdirect content, tools or services through a third-party platform: you do so at your own risk'
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://about.healthdirect.gov.au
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
name: Healthdirect Australia
provenance_date: '2026-11-09'
provider_name: Healthdirect Australia
provider_slug: healthdirect
slug: healthdirect-ai-preferences
source_date: '2026-11-09'
source_filename: healthdirect-ai-preferences.yml
source_heading: AI Preferences
source_page: https://about.healthdirect.gov.au/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Healthdirect Australia\naid: healthdirect\nurl: https://about.healthdirect.gov.au/terms-of-use\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: 'Where you access Healthdirect content, tools or services through a third-party platform: you do so at your\n    own risk'\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n\
  \  llms_txt_url: null\n  x-probed: https://about.healthdirect.gov.au\n"
source_yaml_url: https://artifacts.apis.io/healthdirect/ai-preferences/healthdirect-ai-preferences.yml
stated_fields:
- ai_use
summary_line: 1 quoted statement, read from Healthdirect Australia's own page on 2026-11-09.
synthetic: false
tags:
- Healthcare
- Australia
- FHIR
- HL7
- Interoperability
- Provider Directory
- National Health System
- Health Services Directory
- Telehealth
- Digital Health
- Appointments
---
