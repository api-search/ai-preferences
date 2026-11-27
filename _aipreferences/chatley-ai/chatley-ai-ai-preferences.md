---
api_specs:
- filename: chatley-ai-openapi-generated.yml
  format: yaml
  label: Chatley Developer API
  slug: developer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chatley-ai/openapi/_ae-authored/chatley-ai-openapi-generated.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Reverse engineer, scrape, or probe the Services except as expressly permitted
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
    llms_txt_url: https://chatley.ai/llms.txt
    x-probed: https://chatley.ai
  train_ai:
    stance: prohibited
    text: We do not use your specific personal information, proprietary business data, or conversation transcripts to train foundational AI models.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Chatley AI
provenance_date: '2026-11-09'
provider_name: Chatley AI
provider_slug: chatley-ai
slug: chatley-ai-ai-preferences
source_date: '2026-11-09'
source_filename: chatley-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.chatley.ai/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Chatley AI\naid: chatley-ai\nurl: https://www.chatley.ai/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We do not use your specific personal information, proprietary business data, or conversation transcripts\n    to train foundational AI models.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Reverse engineer, scrape, or probe the Services except as expressly permitted\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n\
  \  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://chatley.ai/llms.txt\n  x-probed: https://chatley.ai\n"
source_yaml_url: https://artifacts.apis.io/chatley-ai/ai-preferences/chatley-ai-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Chatley AI's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Voice Agents
- Conversational AI
- AI Receptionist
- Telephony
- SMS
- White Label
- MCP
- Lead Generation
---
