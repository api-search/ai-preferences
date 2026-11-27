---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: cause or permit automated queries on the API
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
    llms_txt_url: https://www.soundhound.com/llms.txt
    x-probed: https://soundhound.com
  train_ai:
    stance: conditional
    text: train voice and generative artificial intelligence services provided by SoundHound (“SoundHound Business Purposes ”)
  train_genai:
    stance: conditional
    text: train voice and generative artificial intelligence services provided by SoundHound
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: SoundHound
provenance_date: '2026-11-10'
provider_name: SoundHound
provider_slug: soundhound
slug: soundhound-ai-preferences
source_date: '2026-11-10'
source_filename: soundhound-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.houndify.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: SoundHound\naid: soundhound\nurl: https://www.houndify.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: train voice and generative artificial intelligence services provided by SoundHound (“SoundHound Business\n    Purposes ”)\ntrain_genai:\n  stance: conditional\n  text: train voice and generative artificial intelligence services provided by SoundHound\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: cause or permit automated queries on the API\nagent_purchases:\n  stance: unstated\n\
  \  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.soundhound.com/llms.txt\n  x-probed: https://soundhound.com\n"
source_yaml_url: https://artifacts.apis.io/soundhound/ai-preferences/soundhound-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_actions
summary_line: 3 quoted statements, read from SoundHound's own page on 2026-11-10.
synthetic: false
tags:
- Voice AI
- Conversational AI
- Music Recognition
- Audio Intelligence
- Speech Recognition
- Natural Language Processing
- Music
---
