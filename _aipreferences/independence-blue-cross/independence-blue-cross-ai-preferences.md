---
api_specs:
- filename: independence-blue-cross-formulary-api-openapi.yml
  format: yaml
  label: Independence Blue Cross Formulary API
  slug: independence-blue-cross-formulary-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/independence-blue-cross/openapi/independence-blue-cross-formulary-api-openapi.yml
- filename: independence-blue-cross-patient-access-api-openapi.yml
  format: yaml
  label: Independence Blue Cross Patient Access API
  slug: independence-blue-cross-patient-access-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/independence-blue-cross/openapi/independence-blue-cross-patient-access-api-openapi.yml
- filename: independence-blue-cross-provider-directory-api-openapi.yml
  format: yaml
  label: Independence Blue Cross Provider Directory API
  slug: independence-blue-cross-provider-directory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/independence-blue-cross/openapi/independence-blue-cross-provider-directory-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: conditional
    text: You and Your Company may not (a) access the APIs by means other than an application that has been registered with IBC to access the APIs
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
    llms_txt_url: https://www.ibx.com/llms.txt
    x-probed: https://www.ibx.com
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
name: Independence Blue Cross
provenance_date: '2026-11-09'
provider_name: Independence Blue Cross
provider_slug: independence-blue-cross
slug: independence-blue-cross-ai-preferences
source_date: '2026-11-09'
source_filename: independence-blue-cross-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.ibx.com/htdocs/custom/tnc/Developer%20Portal%20TandC.pdf
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Independence Blue Cross\naid: independence-blue-cross\nurl: https://www.ibx.com/htdocs/custom/tnc/Developer%20Portal%20TandC.pdf\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: You and Your Company may not (a) access the APIs by means other than an application that has been registered\n    with IBC to access the APIs\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header:\
  \ false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.ibx.com/llms.txt\n  x-probed: https://www.ibx.com\n"
source_yaml_url: https://artifacts.apis.io/independence-blue-cross/ai-preferences/independence-blue-cross-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Independence Blue Cross's own page on 2026-11-09.
synthetic: false
tags:
- Healthcare
- Health Insurance
- Blue Cross Blue Shield
- Managed Care
- Medicare
- Medicare Advantage
- Medicaid
- CHIP
- Commercial
- Dental
- Vision
- Behavioral Health
- Pharmacy Benefits
- Interoperability
- FHIR
- SMART on FHIR
- CMS
- Patient Access
- Provider Directory
- Drug Formulary
- Transparency In Coverage
---
