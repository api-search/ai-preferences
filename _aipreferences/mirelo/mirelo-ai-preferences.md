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
    text: Based on the Input, the Services use the AI Models to generate, refine, and fine-tune audio, transcriptions, MIDI, MusicXML and score files
  signals:
    ai_txt_url: https://mirelo.ai/ai.txt
    aipref_header: false
    content_signals: false
    llms_txt_url: https://mirelo.ai/llms.txt
    x-probed: https://mirelo.ai
  train_ai:
    stance: conditional
    text: You grant Mirelo a non-exclusive, worldwide, royalty-free, sublicenseable license to use your Input and Output for the purpose of training the AI Models
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Mirelo
provenance_date: '2026-11-10'
provider_name: Mirelo
provider_slug: mirelo
slug: mirelo-ai-preferences
source_date: '2026-11-10'
source_filename: mirelo-ai-preferences.yml
source_heading: AI Preferences
source_page: https://mirelo.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Mirelo\naid: mirelo\nurl: https://mirelo.ai/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: You grant Mirelo a non-exclusive, worldwide, royalty-free, sublicenseable license to use your Input and\n    Output for the purpose of training the AI Models\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Based on the Input, the Services use the AI Models to generate, refine, and fine-tune audio, transcriptions,\n    MIDI, MusicXML and score files\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\n\
  agent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: https://mirelo.ai/ai.txt\n  llms_txt_url: https://mirelo.ai/llms.txt\n  x-probed: https://mirelo.ai\n"
source_yaml_url: https://artifacts.apis.io/mirelo/ai-preferences/mirelo-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
summary_line: 2 quoted statements, read from Mirelo's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Audio
- Sound Effects
- Generative AI
- Video
- Text to Audio
- Audio to MIDI
- Machine Learning
---
