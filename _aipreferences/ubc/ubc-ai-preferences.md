---
api_specs:
- filename: ubc-access-api-openapi.yml
  format: yaml
  label: UBC Library Abacus Dataverse API
  slug: abacus-dataverse
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ubc/openapi/ubc-access-api-openapi.yml
- filename: ubc-collections-api-openapi.yml
  format: yaml
  label: University of British Columbia Collections API
  slug: ubc-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ubc/openapi/ubc-collections-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You agree that you will not use any robot, spider, other automatic device, or manual process to impose an "unreasonable or disproportionately large load" on UBC’s infrastructure.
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
    x-probed: https://www.ubc.ca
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
name: University of British Columbia
provenance_date: '2026-11-10'
provider_name: University of British Columbia
provider_slug: ubc
slug: ubc-ai-preferences
source_date: '2026-11-10'
source_filename: ubc-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.ubc.ca/site/legal.html
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: University of British Columbia\naid: ubc\nurl: https://www.ubc.ca/site/legal.html\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: You agree that you will not use any robot, spider, other automatic device, or manual process to impose an\n    \"unreasonable or disproportionately large load\" on UBC’s infrastructure.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n\
  \  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.ubc.ca\n"
source_yaml_url: https://artifacts.apis.io/ubc/ai-preferences/ubc-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from University of British Columbia's own page on 2026-11-10.
synthetic: false
tags:
- Education
- Higher Education
- University
- Public Research University
- Canada
- British Columbia
- U15
- Library
- Digital Collections
- Research Data
- Research Repository
- Open Data
- Identity Federation
- OAI-PMH
- IIIF
- Dataverse
---
