---
api_specs:
- filename: university-of-cambridge-group-api-openapi.yml
  format: yaml
  label: University of Cambridge Group API
  slug: university-of-cambridge-group-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-cambridge/openapi/university-of-cambridge-group-api-openapi.yml
- filename: university-of-cambridge-ibis-api-openapi.yml
  format: yaml
  label: University of Cambridge Ibis API
  slug: university-of-cambridge-ibis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-cambridge/openapi/university-of-cambridge-ibis-api-openapi.yml
- filename: university-of-cambridge-institution-api-openapi.yml
  format: yaml
  label: University of Cambridge Institution API
  slug: university-of-cambridge-institution-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-cambridge/openapi/university-of-cambridge-institution-api-openapi.yml
- filename: university-of-cambridge-person-api-openapi.yml
  format: yaml
  label: University of Cambridge Person API
  slug: university-of-cambridge-person-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-cambridge/openapi/university-of-cambridge-person-api-openapi.yml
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
    llms_txt_url: null
    x-probed: https://www.cam.ac.uk
  train_ai:
    stance: prohibited
    text: Under the enterprise contracts, our code and data are not used for model training
  train_genai:
    stance: prohibited
    text: Under the enterprise contracts, our code and data are not used for model training
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: University of Cambridge
provenance_date: '2026-11-10'
provider_name: University of Cambridge
provider_slug: university-of-cambridge
slug: university-of-cambridge-ai-preferences
source_date: '2026-11-10'
source_filename: university-of-cambridge-ai-preferences.yml
source_heading: AI Preferences
source_page: https://guidebook.devops.uis.cam.ac.uk/standards/genai-policy/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: University of Cambridge\naid: university-of-cambridge\nurl: https://guidebook.devops.uis.cam.ac.uk/standards/genai-policy/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Under the enterprise contracts, our code and data are not used for model training\ntrain_genai:\n  stance: prohibited\n  text: Under the enterprise contracts, our code and data are not used for model training\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header:\
  \ false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.cam.ac.uk\n"
source_yaml_url: https://artifacts.apis.io/university-of-cambridge/ai-preferences/university-of-cambridge-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
summary_line: 2 quoted statements, read from University of Cambridge's own page on 2026-11-10.
synthetic: false
tags:
- Education
- Higher Education
- University
- Research
- United Kingdom
- Russell Group
- Identity
- Identity Federation
- Research Data
- Open Access
- Research Repository
- Library
- Digital Collections
- Developer Tools
---
