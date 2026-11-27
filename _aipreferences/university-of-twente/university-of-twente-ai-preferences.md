---
api_specs:
- filename: university-of-twente-energy-api-openapi.yml
  format: yaml
  label: University of Twente Energy API
  slug: energy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-twente/openapi/university-of-twente-energy-api-openapi.yml
- filename: university-of-twente-dashboard-api-openapi.yml
  format: yaml
  label: University of Twente Dashboard API
  slug: university-of-twente-dashboard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-twente/openapi/university-of-twente-dashboard-api-openapi.yml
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
    stance: conditional
    text: Paid licences must go through contract management to ensure legal and security checks.
  ai_use:
    stance: conditional
    text: Can I use ChatGPT or other generative AI tools for my work or studies? Yes, but do so consciously and responsibly.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.utwente.nl/llms.txt
    x-probed: https://www.utwente.nl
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
name: University of Twente
provenance_date: '2026-11-10'
provider_name: University of Twente
provider_slug: university-of-twente
slug: university-of-twente-ai-preferences
source_date: '2026-11-10'
source_filename: university-of-twente-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.utwente.nl/en/service-portal/dossiers/ai/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: University of Twente\naid: university-of-twente\nurl: https://www.utwente.nl/en/service-portal/dossiers/ai/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: Can I use ChatGPT or other generative AI tools for my work or studies? Yes, but do so consciously and responsibly.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: conditional\n  text: Paid licences must go through contract management to ensure legal and security\
  \ checks.\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.utwente.nl/llms.txt\n  x-probed: https://www.utwente.nl\n"
source_yaml_url: https://artifacts.apis.io/university-of-twente/ai-preferences/university-of-twente-ai-preferences.yml
stated_fields:
- ai_use
- agent_purchases
summary_line: 2 quoted statements, read from University of Twente's own page on 2026-11-10.
synthetic: false
tags:
- University
- Higher Education
- Education
- Technical University
- Netherlands
- Europe
- Open Data
- Energy
- Sustainability
- Research Data
- Identity Federation
- Student Mobility
- Open Science
---
