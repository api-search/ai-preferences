---
api_specs:
- filename: medplum-fhir-api-openapi.yml
  format: yaml
  label: Medplum Fhir API
  slug: medplum-fhir-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/medplum/openapi/medplum-fhir-api-openapi.yml
claim_count: 2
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
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.medplum.com/llms.txt
    x-probed: https://www.medplum.com
  train_ai:
    stance: prohibited
    text: You may not use CPT content to train, fine-tune, or otherwise adapt any artificial intelligence or machine learning model
  train_genai:
    stance: prohibited
    text: deposit or copy CPT content into any public-facing generative AI system
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Medplum
provenance_date: '2026-11-10'
provider_name: Medplum
provider_slug: medplum
slug: medplum-ai-preferences
source_date: '2026-11-10'
source_filename: medplum-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.medplum.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Medplum\naid: medplum\nurl: https://www.medplum.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: prohibited\n  text: You may not use CPT content to train, fine-tune, or otherwise adapt any artificial intelligence or machine\n    learning model\ntrain_genai:\n  stance: prohibited\n  text: deposit or copy CPT content into any public-facing generative AI system\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header:\
  \ false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.medplum.com/llms.txt\n  x-probed: https://www.medplum.com\n"
source_yaml_url: https://artifacts.apis.io/medplum/ai-preferences/medplum-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
summary_line: 2 quoted statements, read from Medplum's own page on 2026-11-10.
synthetic: false
tags:
- Healthcare
- FHIR
- Open Source
- Developer Platform
- HIPAA
- SMART on FHIR
- Clinical
- Interoperability
---
