---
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
    llms_txt_url: https://nefesh.ai/llms.txt
    x-probed: https://nefesh.ai
  train_ai:
    stance: conditional
    text: The Customer may not use API responses, output data, model scores, or any derivative data to train, fine-tune, distill, or otherwise develop competing machine learning models, algorithms, or services without prior written consent from Nefesh AI.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Nefesh AI
provenance_date: '2026-11-10'
provider_name: Nefesh AI
provider_slug: nefesh-ai
slug: nefesh-ai-ai-preferences
source_date: '2026-11-10'
source_filename: nefesh-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://nefesh.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Nefesh AI\naid: nefesh-ai\nurl: https://nefesh.ai/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: The Customer may not use API responses, output data, model scores, or any derivative data to train, fine-tune,\n    distill, or otherwise develop competing machine learning models, algorithms, or services without prior written\n    consent from Nefesh AI.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n\
  \  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://nefesh.ai/llms.txt\n  x-probed: https://nefesh.ai\n"
source_yaml_url: https://artifacts.apis.io/nefesh-ai/ai-preferences/nefesh-ai-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from Nefesh AI's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Biometrics
- Human State
- Stress Detection
- Emotion AI
- AI Agents
- MCP
- A2A
- LLM Gateway
- Wearables
- Digital Health
- Middleware
---
