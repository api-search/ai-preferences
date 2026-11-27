---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Using automated systems to abuse our service or circumvent usage limits
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: You grant Youart a limited license to process your content for the purpose of providing our AI services.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://youart.ai/llms.txt
    x-probed: https://youart.ai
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
name: Youart
provenance_date: '2026-11-10'
provider_name: Youart
provider_slug: youart
slug: youart-ai-preferences
source_date: '2026-11-10'
source_filename: youart-ai-preferences.yml
source_heading: AI Preferences
source_page: https://youart.ai/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Youart\naid: youart\nurl: https://youart.ai/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: You grant Youart a limited license to process your content for the purpose of providing our AI services.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Using automated systems to abuse our service or circumvent usage limits\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url:\
  \ null\n  llms_txt_url: https://youart.ai/llms.txt\n  x-probed: https://youart.ai\n"
source_yaml_url: https://artifacts.apis.io/youart/ai-preferences/youart-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from Youart's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Generative AI
- Image Generation
- Video Generation
- Text-to-Speech
- Creative Tools
- MCP
- AI Agents
- Y Combinator
---
