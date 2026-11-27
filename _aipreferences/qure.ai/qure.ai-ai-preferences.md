---
api_specs:
- filename: qure.ai-fetch-results-api-openapi.yml
  format: yaml
  label: Qure.ai Fetch Results API
  slug: qure.ai-fetch-results-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qure.ai/openapi/qure.ai-fetch-results-api-openapi.yml
- filename: qure.ai-initiate-computation-api-openapi.yml
  format: yaml
  label: Qure.ai Initiate Computation API
  slug: qure.ai-initiate-computation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qure.ai/openapi/qure.ai-initiate-computation-api-openapi.yml
- filename: qure.ai-upload-dicoms-api-openapi.yml
  format: yaml
  label: Qure.ai Upload DICOMs API
  slug: qure.ai-upload-dicoms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qure.ai/openapi/qure.ai-upload-dicoms-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: '"crawl," "scrape," or "spider" any page, data, or portion of or relating to the Services (through use of manual or automated means)'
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
    x-probed: https://www.qure.ai
  train_ai:
    stance: conditional
    text: Customer agrees not to use the Services or Output to build, train, benchmark, or enhance any machine learning models, algorithms, or services that may compete with or replicate the functionality of Qure's Services.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Qure.ai
provenance_date: '2026-11-10'
provider_name: Qure.ai
provider_slug: qure.ai
slug: qure.ai-ai-preferences
source_date: '2026-11-10'
source_filename: qure.ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.qure.ai/us/legal
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Qure.ai\naid: qure.ai\nurl: https://www.qure.ai/us/legal\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: Customer agrees not to use the Services or Output to build, train, benchmark, or enhance any machine learning\n    models, algorithms, or services that may compete with or replicate the functionality of Qure's Services.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: '\"crawl,\" \"scrape,\" or \"spider\" any page, data, or portion of or relating\
  \ to the Services (through use of\n    manual or automated means)'\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.qure.ai\n"
source_yaml_url: https://artifacts.apis.io/qure.ai/ai-preferences/qure.ai-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Qure.ai's own page on 2026-11-10.
synthetic: false
tags:
- Artificial Intelligence
- Healthcare
- Medical Imaging
- Radiology
- Machine Learning
- DICOM
- Diagnostics
- Clinical Decision Support
- Health Tech
- Company
---
