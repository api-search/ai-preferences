---
api_specs:
- filename: university-of-birmingham-constructions-api-openapi.yml
  format: yaml
  label: English Constructicon API
  slug: english-constructicon
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-birmingham/openapi/university-of-birmingham-constructions-api-openapi.yml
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
    text: Unless explicitly stated otherwise, students should assume that the use of generative AI within an assessment or assignment is not permitted.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.birmingham.ac.uk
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
name: University of Birmingham
provenance_date: '2026-11-10'
provider_name: University of Birmingham
provider_slug: university-of-birmingham
slug: university-of-birmingham-ai-preferences
source_date: '2026-11-10'
source_filename: university-of-birmingham-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.birmingham.ac.uk/libraries/education-excellence/gai
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: University of Birmingham\naid: university-of-birmingham\nurl: https://www.birmingham.ac.uk/libraries/education-excellence/gai\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: Unless explicitly stated otherwise, students should assume that the use of generative AI within an assessment\n    or assignment is not permitted.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header:\
  \ false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.birmingham.ac.uk\n"
source_yaml_url: https://artifacts.apis.io/university-of-birmingham/ai-preferences/university-of-birmingham-ai-preferences.yml
stated_fields:
- ai_use
summary_line: 1 quoted statement, read from University of Birmingham's own page on 2026-11-10.
synthetic: false
tags:
- Education
- Higher Education
- University
- United Kingdom
- Russell Group
- Research
- Research Data
- Open Access
- Repository
- OAI-PMH
- Identity Federation
- Library
- Research Computing
---
