---
api_specs:
- filename: anu-harvesting-api-openapi.yml
  format: yaml
  label: Australian National University Harvesting API
  slug: anu-harvesting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anu/openapi/anu-harvesting-api-openapi.yml
- filename: anu-random-numbers-api-openapi.yml
  format: yaml
  label: Australian National University Random Numbers API
  slug: anu-random-numbers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anu/openapi/anu-random-numbers-api-openapi.yml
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
    text: Only utilise AI solution/software approved for use by the University, to ensure appropriate data governance, information security and licencing.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.anu.edu.au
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
name: Australian National University
provenance_date: '2026-11-09'
provider_name: Australian National University
provider_slug: anu
slug: anu-ai-preferences
source_date: '2026-11-09'
source_filename: anu-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.anu.edu.au/privacy/training-and-resources/generative-ai-and-data-governance
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Australian National University\naid: anu\nurl: https://www.anu.edu.au/privacy/training-and-resources/generative-ai-and-data-governance\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: Only utilise AI solution/software approved for use by the University, to ensure appropriate data governance,\n    information security and licencing.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n\
  \  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.anu.edu.au\n"
source_yaml_url: https://artifacts.apis.io/anu/ai-preferences/anu-ai-preferences.yml
stated_fields:
- ai_use
summary_line: 1 quoted statement, read from Australian National University's own page on 2026-11-09.
synthetic: false
tags:
- University
- Higher Education
- Education
- Research
- Australia
- Group of Eight
- Research Repository
- Identity Federation
- Open Access
- Quantum
- Random Numbers
- OAI-PMH
---
