---
claim_count: 3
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
    text: It exposes a single, OpenAI-style HTTP interface and a task queue that route your requests to third-party AI model providers, then return the results to you.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://hotapi.ai/llms.txt
    x-probed: https://hotapi.ai
  train_ai:
    stance: prohibited
    text: We do not use your prompts or outputs to train models, and we do not sell them.
  train_genai:
    stance: prohibited
    text: We do not use your prompts or outputs to train models, and we do not sell them.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: hotapi-ai
provenance_date: '2026-11-09'
provider_name: hotapi-ai
provider_slug: hotapi-ai
slug: hotapi-ai-ai-preferences
source_date: '2026-11-09'
source_filename: hotapi-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://hotapi.ai/en/legal/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: hotapi-ai\naid: hotapi-ai\nurl: https://hotapi.ai/en/legal/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We do not use your prompts or outputs to train models, and we do not sell them.\ntrain_genai:\n  stance: prohibited\n  text: We do not use your prompts or outputs to train models, and we do not sell them.\nai_use:\n  stance: allowed\n  text: It exposes a single, OpenAI-style HTTP interface and a task queue that route your requests to third-party\n    AI model providers, then return the results to you.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance:\
  \ unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://hotapi.ai/llms.txt\n  x-probed: https://hotapi.ai\n"
source_yaml_url: https://artifacts.apis.io/hotapi-ai/ai-preferences/hotapi-ai-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
summary_line: 3 quoted statements, read from hotapi-ai's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- NSFW
- Chat
- Image Generation
- Video Generation
- Voice Generation
---
