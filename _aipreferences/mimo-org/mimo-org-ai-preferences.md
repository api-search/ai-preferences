---
api_specs:
- filename: mimo-org-openapi-generated.yml
  format: yaml
  label: Mimo API
  slug: mimo-org-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mimo-org/openapi/_ae-authored/mimo-org-openapi-generated.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Any other use, in particular any copy, display, download, post, reproduce, republish, scrape, transfer, or transmission
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: Certain Services allow you to submit requests to AI-based systems (“Messages”) in order to receive program code, images, information, text, translations, or other material (“Output”).
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://mimo.org
  train_ai:
    stance: prohibited
    text: You may not use the Services or any Output to develop, train, or improve competing products, services, or AI models
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Mimo
provenance_date: '2026-11-10'
provider_name: Mimo
provider_slug: mimo-org
slug: mimo-org-ai-preferences
source_date: '2026-11-10'
source_filename: mimo-org-ai-preferences.yml
source_heading: AI Preferences
source_page: https://mimo.org/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Mimo\naid: mimo-org\nurl: https://mimo.org/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: You may not use the Services or any Output to develop, train, or improve competing products, services, or\n    AI models\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Certain Services allow you to submit requests to AI-based systems (“Messages”) in order to receive program\n    code, images, information, text, translations, or other material (“Output”).\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text:\
  \ Any other use, in particular any copy, display, download, post, reproduce, republish, scrape, transfer,\n    or transmission\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://mimo.org\n"
source_yaml_url: https://artifacts.apis.io/mimo-org/ai-preferences/mimo-org-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Mimo's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Education
- Coding
- Mobile App
- Learning Platform
---
