---
api_specs:
- filename: university-of-bristol-oai-pmh-api-openapi.yml
  format: yaml
  label: University of Bristol OAI PMH API
  slug: university-of-bristol-oai-pmh-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-bristol/openapi/university-of-bristol-oai-pmh-api-openapi.yml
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
    stance: prohibited
    text: you are not permitted to use generative AI tools to write any text that is used in your thesis or in your APM reports
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.bristol.ac.uk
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
name: University of Bristol
provenance_date: '2026-11-10'
provider_name: University of Bristol
provider_slug: university-of-bristol
slug: university-of-bristol-ai-preferences
source_date: '2026-11-10'
source_filename: university-of-bristol-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.bristol.ac.uk/academic-quality/pg/ai-tools-and-thesis-writing/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: University of Bristol\naid: university-of-bristol\nurl: https://www.bristol.ac.uk/academic-quality/pg/ai-tools-and-thesis-writing/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: prohibited\n  text: you are not permitted to use generative AI tools to write any text that is used in your thesis or in your\n    APM reports\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals:\
  \ false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.bristol.ac.uk\n"
source_yaml_url: https://artifacts.apis.io/university-of-bristol/ai-preferences/university-of-bristol-ai-preferences.yml
stated_fields:
- ai_use
summary_line: 1 quoted statement, read from University of Bristol's own page on 2026-11-10.
synthetic: false
tags:
- University
- Higher Education
- Education
- United Kingdom
- Russell Group
- Research Data
- Research Repository
- Metadata Harvesting
- OAI-PMH
- Identity Federation
- Open Data
---
