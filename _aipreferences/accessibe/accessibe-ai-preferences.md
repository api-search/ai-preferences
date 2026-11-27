---
api_specs:
- filename: accessibe-accounts-api-openapi.yml
  format: yaml
  label: accessiBe Accounts API
  slug: accessibe-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accessibe/openapi/accessibe-accounts-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: interfere with, disrupt, overburden, or impair the Services or any connected systems or networks
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: We may use information from Customer Website and its accessibility features to power our accessibility-focused search engine
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://accessibe.com/llms.txt
    x-probed: https://accessibe.com
  train_ai:
    stance: conditional
    text: We may use information from Customer Website and its accessibility features to power our accessibility-focused search engine and to train our Artificial Intelligence. You have the right to opt-out of the use of your Website information in these circumstances, by notifying us in writing at any time.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: accessiBe
provenance_date: '2026-11-09'
provider_name: accessiBe
provider_slug: accessibe
slug: accessibe-ai-preferences
source_date: '2026-11-09'
source_filename: accessibe-ai-preferences.yml
source_heading: AI Preferences
source_page: https://accessibe.com/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: accessiBe\naid: accessibe\nurl: https://accessibe.com/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: conditional\n  text: We may use information from Customer Website and its accessibility features to power our accessibility-focused\n    search engine and to train our Artificial Intelligence. You have the right to opt-out of the use of your Website\n    information in these circumstances, by notifying us in writing at any time.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: We may use information from Customer Website and its accessibility\
  \ features to power our accessibility-focused\n    search engine\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: interfere with, disrupt, overburden, or impair the Services or any connected systems or networks\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://accessibe.com/llms.txt\n  x-probed: https://accessibe.com\n"
source_yaml_url: https://artifacts.apis.io/accessibe/ai-preferences/accessibe-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from accessiBe's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Accessibility
- Web Accessibility
- WCAG
- ADA Compliance
- Compliance
- Developer Tools
- Testing
- Quality Assurance
- Artificial Intelligence
---
