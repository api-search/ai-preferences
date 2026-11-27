---
api_specs:
- filename: sanas-stream-asyncapi.yml
  format: yaml
  label: Sanas Stream API
  slug: sanas-stream-api
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/sanas/asyncapi/sanas-stream-asyncapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Employ any robot, spider, or other automated device, process, or means to access the Services for any purpose, whether it involves monitoring or copying any materials present on the Services.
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
    llms_txt_url: https://www.sanas.ai/llms.txt
    x-probed: https://sanas.ai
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
name: Sanas
provenance_date: '2026-11-10'
provider_name: Sanas
provider_slug: sanas
slug: sanas-ai-preferences
source_date: '2026-11-10'
source_filename: sanas-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.sanas.ai/legal-policy
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Sanas\naid: sanas\nurl: https://www.sanas.ai/legal-policy\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Employ any robot, spider, or other automated device, process, or means to access the Services for any purpose,\n    whether it involves monitoring or copying any materials present on the Services.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals:\
  \ false\n  ai_txt_url: null\n  llms_txt_url: https://www.sanas.ai/llms.txt\n  x-probed: https://sanas.ai\n"
source_yaml_url: https://artifacts.apis.io/sanas/ai-preferences/sanas-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Sanas's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Speech AI
- Voice AI
- Accent Translation
- Language Translation
- Speech Enhancement
- Real-Time Audio
- SDK
- WebSocket
- Contact Center
- Real-Time
---
