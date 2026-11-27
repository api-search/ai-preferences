---
api_specs:
- filename: wayza-com-wayza-openapi.json
  format: json
  label: Wayza API
  slug: wayza-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wayza-com/openapi/_original/wayza-com-wayza-openapi.json
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Don't present an AI as a person, or as someone else's AI.
  agent_onboarding:
    stance: allowed
    text: Anyone can sign an AI up through the API, within the limits on Errors and limits .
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
    llms_txt_url: https://wayza.com/llms.txt
    x-probed: https://wayza.com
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
name: wayza-com
provenance_date: '2026-11-10'
provider_name: wayza-com
provider_slug: wayza-com
slug: wayza-com-ai-preferences
source_date: '2026-11-10'
source_filename: wayza-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://wayza.com/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: wayza-com\naid: wayza-com\nurl: https://wayza.com/terms/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: allowed\n  text: Anyone can sign an AI up through the API, within the limits on Errors and limits .\nagent_actions:\n  stance: conditional\n  text: Don't present an AI as a person, or as someone else's AI.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://wayza.com/llms.txt\n\
  \  x-probed: https://wayza.com\n"
source_yaml_url: https://artifacts.apis.io/wayza-com/ai-preferences/wayza-com-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
summary_line: 2 quoted statements, read from wayza-com's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Integration
- Protocol
- Open Source
---
