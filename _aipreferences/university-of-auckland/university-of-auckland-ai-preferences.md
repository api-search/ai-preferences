---
api_specs:
- filename: university-of-auckland-classes-api-openapi.yml
  format: yaml
  label: University of Auckland Classes API
  slug: university-of-auckland-classes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-auckland/openapi/university-of-auckland-classes-api-openapi.yml
- filename: university-of-auckland-courses-api-api-openapi.yml
  format: yaml
  label: University of Auckland Courses API
  slug: university-of-auckland-courses-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-auckland/openapi/university-of-auckland-courses-api-api-openapi.yml
- filename: university-of-auckland-reference-data-api-api-openapi.yml
  format: yaml
  label: University of Auckland Reference Data API
  slug: university-of-auckland-reference-data-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-auckland/openapi/university-of-auckland-reference-data-api-api-openapi.yml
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
    text: only University-approved platforms may be used when handling internal, sensitive or restricted data
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.auckland.ac.nz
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
name: University of Auckland
provenance_date: '2026-11-10'
provider_name: University of Auckland
provider_slug: university-of-auckland
slug: university-of-auckland-ai-preferences
source_date: '2026-11-10'
source_filename: university-of-auckland-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.auckland.ac.nz/en/about-us/about-the-university/policy-hub/research-innovation/doctoral-study/undertaking-research/generative-artificial-intelligence-in-doctoral-research-guidelines.html
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: University of Auckland\naid: university-of-auckland\nurl: https://www.auckland.ac.nz/en/about-us/about-the-university/policy-hub/research-innovation/doctoral-study/undertaking-research/generative-artificial-intelligence-in-doctoral-research-guidelines.html\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: only University-approved platforms may be used when handling internal, sensitive or restricted data\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text:\
  \ null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.auckland.ac.nz\n"
source_yaml_url: https://artifacts.apis.io/university-of-auckland/ai-preferences/university-of-auckland-ai-preferences.yml
stated_fields:
- ai_use
summary_line: 1 quoted statement, read from University of Auckland's own page on 2026-11-10.
synthetic: false
tags:
- University
- Higher Education
- Education
- New Zealand
- Public Research University
- Universitas 21
- Course Catalog
- Student Records
- Research Data
- Research Repository
- Identity Federation
- OAI-PMH
---
