---
api_specs:
- filename: cyrisma-openapi-generated.yml
  format: yaml
  label: CYRISMA API
  slug: cyrisma-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyrisma/openapi/_ae-authored/cyrisma-openapi-generated.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use any data mining, robots or similar data gathering or extraction methods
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
    x-probed: https://www.cyrisma.com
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
name: CYRISMA
provenance_date: '2026-11-09'
provider_name: CYRISMA
provider_slug: cyrisma
slug: cyrisma-ai-preferences
source_date: '2026-11-09'
source_filename: cyrisma-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.cyrisma.com/legal/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: CYRISMA\naid: cyrisma\nurl: https://www.cyrisma.com/legal/terms-of-use\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use any data mining, robots or similar data gathering or extraction methods\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.cyrisma.com\n"
source_yaml_url: https://artifacts.apis.io/cyrisma/ai-preferences/cyrisma-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from CYRISMA's own page on 2026-11-09.
synthetic: false
tags:
- Cybersecurity
- Software-as-a-Service
- Risk Management
- Compliance
- Vulnerability Management
- MSP
---
