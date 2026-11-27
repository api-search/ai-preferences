---
api_specs:
- filename: llms.txt
  format: yaml
  label: Motive Fleet API
  slug: motive-fleet-api
  spec_type: OpenAPI
  url: https://developer-docs.gomotive.com/llms.txt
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
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://gomotive.com/llms.txt
    x-probed: https://gomotive.com
  train_ai:
    stance: prohibited
    text: Process the User Data to determine or infer personally identifiable information of any individuals or to create derivatives, aggregations or other models built upon the User Data.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Motive
provenance_date: '2026-11-10'
provider_name: Motive
provider_slug: motive
slug: motive-ai-preferences
source_date: '2026-11-10'
source_filename: motive-ai-preferences.yml
source_heading: AI Preferences
source_page: https://gomotive.com/legal/api-terms-of-service/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Motive\naid: motive\nurl: https://gomotive.com/legal/api-terms-of-service/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Process the User Data to determine or infer personally identifiable information of any individuals or to\n    create derivatives, aggregations or other models built upon the User Data.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals:\
  \ false\n  ai_txt_url: null\n  llms_txt_url: https://gomotive.com/llms.txt\n  x-probed: https://gomotive.com\n"
source_yaml_url: https://artifacts.apis.io/motive/ai-preferences/motive-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from Motive's own page on 2026-11-10.
synthetic: false
tags:
- Fleet Management
- Trucking
- Logistics
- GPS Tracking
- Hours of Service
- ELD
- IFTA
- Dash Cam
- Dispatch
- Compliance
- Driver Management
- Telematics
---
