---
api_specs:
- filename: apidog-import-and-export-api-openapi.yml
  format: yaml
  label: Apidog Import And Export API
  slug: apidog-import-and-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apidog/openapi/apidog-import-and-export-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: unstated
    text: null
  agent_onboarding:
    stance: prohibited
    text: Automated account registration (e.g., via bots or scripts) or using false or misleading information is prohibited and may result in account termination.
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
    x-probed: https://apidog.com
  train_ai:
    stance: prohibited
    text: Use Apidog, or any User Content or Service data, for training artificial intelligence, machine learning models, data scraping/mining, or similar automation except as expressly permitted in a written agreement.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Apidog
provenance_date: '2026-11-09'
provider_name: Apidog
provider_slug: apidog
slug: apidog-ai-preferences
source_date: '2026-11-09'
source_filename: apidog-ai-preferences.yml
source_heading: AI Preferences
source_page: https://legal.apidog.com/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Apidog\naid: apidog\nurl: https://legal.apidog.com/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Use Apidog, or any User Content or Service data, for training artificial intelligence, machine learning\n    models, data scraping/mining, or similar automation except as expressly permitted in a written agreement.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: Automated account registration (e.g., via bots or scripts) or using false or misleading information is prohibited\n    and may result in\
  \ account termination.\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://apidog.com\n"
source_yaml_url: https://artifacts.apis.io/apidog/ai-preferences/apidog-ai-preferences.yml
stated_fields:
- train_ai
- agent_onboarding
summary_line: 2 quoted statements, read from Apidog's own page on 2026-11-09.
synthetic: false
tags:
- AI Coding
- API Design
- API Lifecycle
- API Testing
- Collaboration
- Design-First
- Developer Tools
- Documentation
- MCP
- Mocking
- Platform
- Testing
---
