---
claim_count: 2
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
    stance: allowed
    text: By interacting with a Individual AI, you authorize Uare.ai to share the Inputs and context you provide in that interaction with the applicable Individual AI to generate the requested Output.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://uare.ai
  train_ai:
    stance: conditional
    text: in connection with the operation and provision of the Service and Individual AIs, including (if you are a Professional) the training of one or more AI models for your Individual AI(s)
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Uare.ai
provenance_date: '2026-11-10'
provider_name: Uare.ai
provider_slug: uare-ai
slug: uare-ai-ai-preferences
source_date: '2026-11-10'
source_filename: uare-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.uare.ai/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Uare.ai\naid: uare-ai\nurl: https://www.uare.ai/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: conditional\n  text: in connection with the operation and provision of the Service and Individual AIs, including (if you are\n    a Professional) the training of one or more AI models for your Individual AI(s)\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: By interacting with a Individual AI, you authorize Uare.ai to share the Inputs and context you provide in\n    that interaction with the applicable Individual AI to generate the requested\
  \ Output.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://uare.ai\n"
source_yaml_url: https://artifacts.apis.io/uare-ai/ai-preferences/uare-ai-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
summary_line: 2 quoted statements, read from Uare.ai's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Personal AI
- Digital Twin
- Consumer
- Voice
- MCP
---
