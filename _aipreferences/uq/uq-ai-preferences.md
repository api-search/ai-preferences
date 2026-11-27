---
api_specs:
- filename: uq-issues-api-openapi.yml
  format: yaml
  label: University of Queensland Issues API
  slug: uq-issues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uq/openapi/uq-issues-api-openapi.yml
- filename: uq-status-api-openapi.yml
  format: yaml
  label: University of Queensland Status API
  slug: uq-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uq/openapi/uq-status-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Content may not be systematically downloaded, retrieved or stored.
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
    x-probed: https://www.uq.edu.au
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
name: University of Queensland
provenance_date: '2026-11-10'
provider_name: University of Queensland
provider_slug: uq
slug: uq-ai-preferences
source_date: '2026-11-10'
source_filename: uq-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.uq.edu.au/legal/copyright-privacy-disclaimer/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: University of Queensland\naid: uq\nurl: https://www.uq.edu.au/legal/copyright-privacy-disclaimer/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Content may not be systematically downloaded, retrieved or stored.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.uq.edu.au\n"
source_yaml_url: https://artifacts.apis.io/uq/ai-preferences/uq-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from University of Queensland's own page on 2026-11-10.
synthetic: false
tags:
- University
- Higher Education
- Education
- Australia
- Group of Eight
- Research
- Institutional Repository
- Identity Federation
- Status
- Library
- Research Computing
- Open Data
---
