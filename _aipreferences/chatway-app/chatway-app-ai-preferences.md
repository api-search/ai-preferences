---
api_specs:
- filename: chatway-app-openapi-generated.yml
  format: yaml
  label: Chatway API
  slug: chatway-app-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chatway-app/openapi/_ae-authored/chatway-app-openapi-generated.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: By connecting a third-party service, You authorize Chatway to provide that service with access to the data and actions permitted by You.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: You authorize Chatway to process visitor messages and AI Data Sources for the purpose of generating automated responses.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://chatway.app/llms.txt
    x-probed: https://chatway.app
  train_ai:
    stance: prohibited
    text: Chatway does not use Your User Data or visitor conversations to train external public AI models.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Chatway
provenance_date: '2026-11-09'
provider_name: Chatway
provider_slug: chatway-app
slug: chatway-app-ai-preferences
source_date: '2026-11-09'
source_filename: chatway-app-ai-preferences.yml
source_heading: AI Preferences
source_page: https://chatway.app/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Chatway\naid: chatway-app\nurl: https://chatway.app/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Chatway does not use Your User Data or visitor conversations to train external public AI models.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: You authorize Chatway to process visitor messages and AI Data Sources for the purpose of generating automated\n    responses.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: By connecting a third-party service, You authorize Chatway to provide\
  \ that service with access to the data\n    and actions permitted by You.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://chatway.app/llms.txt\n  x-probed: https://chatway.app\n"
source_yaml_url: https://artifacts.apis.io/chatway-app/ai-preferences/chatway-app-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Chatway's own page on 2026-11-09.
synthetic: false
tags:
- Live Chat
- Artificial Intelligence
- Customer Service
- MCP
- Chatbots
- Company
---
