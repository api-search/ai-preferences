---
api_specs:
- filename: university-of-southampton-catalogue-api-openapi.yml
  format: yaml
  label: University of Southampton Catalogue API
  slug: university-of-southampton-catalogue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-southampton/openapi/university-of-southampton-catalogue-api-openapi.yml
- filename: university-of-southampton-datasets-api-openapi.yml
  format: yaml
  label: University of Southampton Datasets API
  slug: university-of-southampton-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-southampton/openapi/university-of-southampton-datasets-api-openapi.yml
- filename: university-of-southampton-eprints-api-openapi.yml
  format: yaml
  label: University of Southampton Eprints API
  slug: university-of-southampton-eprints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-southampton/openapi/university-of-southampton-eprints-api-openapi.yml
- filename: university-of-southampton-oai-pmh-api-openapi.yml
  format: yaml
  label: University of Southampton OAI PMH API
  slug: university-of-southampton-oai-pmh-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-southampton/openapi/university-of-southampton-oai-pmh-api-openapi.yml
- filename: university-of-southampton-resources-api-openapi.yml
  format: yaml
  label: University of Southampton Resources API
  slug: university-of-southampton-resources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-southampton/openapi/university-of-southampton-resources-api-openapi.yml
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
    text: You are allowed to use GenAI tools like ChatGPT to develop your learning and support your studies. However, you should never submit work that has been created or part-created by GenAI for assessments that you claim as your own work.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.southampton.ac.uk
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
name: University of Southampton
provenance_date: '2026-11-10'
provider_name: University of Southampton
provider_slug: university-of-southampton
slug: university-of-southampton-ai-preferences
source_date: '2026-11-10'
source_filename: university-of-southampton-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.southampton.ac.uk/about/governance/regulations-policies/policies/using-gen-ai-during-your-studies
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: University of Southampton\naid: university-of-southampton\nurl: https://www.southampton.ac.uk/about/governance/regulations-policies/policies/using-gen-ai-during-your-studies\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: You are allowed to use GenAI tools like ChatGPT to develop your learning and support your studies. However,\n    you should never submit work that has been created or part-created by GenAI for assessments that you claim as\n    your own work.\nagent_onboarding:\n  stance: unstated\n\
  \  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.southampton.ac.uk\n"
source_yaml_url: https://artifacts.apis.io/university-of-southampton/ai-preferences/university-of-southampton-ai-preferences.yml
stated_fields:
- ai_use
summary_line: 1 quoted statement, read from University of Southampton's own page on 2026-11-10.
synthetic: false
tags:
- University
- Higher Education
- Education
- Russell Group
- United Kingdom
- Open Data
- Linked Data
- Research Repository
- Identity Federation
- OAI-PMH
- Research
- Course Catalog
---
