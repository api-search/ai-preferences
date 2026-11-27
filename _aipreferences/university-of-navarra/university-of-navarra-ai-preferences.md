---
api_specs:
- filename: university-of-navarra-harvesting-api-openapi.yml
  format: yaml
  label: University of Navarra Harvesting API
  slug: university-of-navarra-harvesting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-navarra/openapi/university-of-navarra-harvesting-api-openapi.yml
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
    text: Debe garantizarse que los sistemas de inteligencia artificial se desarrollen y usen conforme a la legislación aplicable sobre privacidad y protección de datos personales y al Reglamento Europeo de Inteligencia Artificial
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://en.unav.edu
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
name: University of Navarra
provenance_date: '2026-11-10'
provider_name: University of Navarra
provider_slug: university-of-navarra
slug: university-of-navarra-ai-preferences
source_date: '2026-11-10'
source_filename: university-of-navarra-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.unav.edu/documents/10162/161278125/Politica+IA.pdf
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: University of Navarra\naid: university-of-navarra\nurl: https://www.unav.edu/documents/10162/161278125/Politica+IA.pdf\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: Debe garantizarse que los sistemas de inteligencia artificial se desarrollen y usen conforme a la legislación\n    aplicable sobre privacidad y protección de datos personales y al Reglamento Europeo de Inteligencia Artificial\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n\
  \  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://en.unav.edu\n"
source_yaml_url: https://artifacts.apis.io/university-of-navarra/ai-preferences/university-of-navarra-ai-preferences.yml
stated_fields:
- ai_use
summary_line: 1 quoted statement, read from University of Navarra's own page on 2026-11-10.
synthetic: false
tags:
- Education
- Higher Education
- University
- Spain
- Private Research University
- Open Access
- Institutional Repository
- Scholarly Publishing
- OAI-PMH
- Identity Federation
- Library
---
