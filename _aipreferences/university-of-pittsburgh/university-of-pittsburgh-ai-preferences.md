---
api_specs:
- filename: university-of-pittsburgh-data-api-openapi.yml
  format: yaml
  label: University of Pittsburgh Data API
  slug: university-of-pittsburgh-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-pittsburgh/openapi/university-of-pittsburgh-data-api-openapi.yml
- filename: university-of-pittsburgh-variables-api-openapi.yml
  format: yaml
  label: University of Pittsburgh Variables API
  slug: university-of-pittsburgh-variables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-pittsburgh/openapi/university-of-pittsburgh-variables-api-openapi.yml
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
    x-probed: https://www.pitt.edu
  train_ai:
    stance: prohibited
    text: 'Your data won''t train AI models: Inputs remain private and are not used for model training.'
  train_genai:
    stance: prohibited
    text: 'Your data won''t train AI models: Inputs remain private and are not used for model training.'
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: University of Pittsburgh
provenance_date: '2026-11-10'
provider_name: University of Pittsburgh
provider_slug: university-of-pittsburgh
slug: university-of-pittsburgh-ai-preferences
source_date: '2026-11-10'
source_filename: university-of-pittsburgh-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.digital.pitt.edu/ai
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: University of Pittsburgh\naid: university-of-pittsburgh\nurl: https://www.digital.pitt.edu/ai\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: 'Your data won''t train AI models: Inputs remain private and are not used for model training.'\ntrain_genai:\n  stance: prohibited\n  text: 'Your data won''t train AI models: Inputs remain private and are not used for model training.'\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header:\
  \ false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.pitt.edu\n"
source_yaml_url: https://artifacts.apis.io/university-of-pittsburgh/ai-preferences/university-of-pittsburgh-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
summary_line: 2 quoted statements, read from University of Pittsburgh's own page on 2026-11-10.
synthetic: false
tags:
- University
- Higher Education
- Education
- United States
- Public Research University
- Research Data
- Open Data
- Epidemiology
- Public Health
- Civic Data
- Scholarly Publishing
- Institutional Repository
- Library
- Identity Federation
- OAI-PMH
- Open Access
---
