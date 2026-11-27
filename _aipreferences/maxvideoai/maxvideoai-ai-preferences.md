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
    text: We may store, process, and display uploaded assets solely to deliver the requested text-to-video or image-to-video renders
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://maxvideoai.com/llms.txt
    x-probed: https://maxvideoai.com
  train_ai:
    stance: conditional
    text: (b) improve routing, safeguards, and underlying models
  train_genai:
    stance: conditional
    text: (b) improve routing, safeguards, and underlying models
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: MaxVideoAI
provenance_date: '2026-11-10'
provider_name: MaxVideoAI
provider_slug: maxvideoai
slug: maxvideoai-ai-preferences
source_date: '2026-11-10'
source_filename: maxvideoai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://maxvideoai.com/legal/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: MaxVideoAI\naid: maxvideoai\nurl: https://maxvideoai.com/legal/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: (b) improve routing, safeguards, and underlying models\ntrain_genai:\n  stance: conditional\n  text: (b) improve routing, safeguards, and underlying models\nai_use:\n  stance: allowed\n  text: We may store, process, and display uploaded assets solely to deliver the requested text-to-video or image-to-video\n    renders\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\n\
  signals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://maxvideoai.com/llms.txt\n  x-probed: https://maxvideoai.com\n"
source_yaml_url: https://artifacts.apis.io/maxvideoai/ai-preferences/maxvideoai-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
summary_line: 3 quoted statements, read from MaxVideoAI's own page on 2026-11-10.
synthetic: false
tags:
- Artificial Intelligence
- Video Generation
- Image Generation
- MCP
- Agent-Native
- Image-to-Video
- Creative Production
- Pay-as-you-go
---
