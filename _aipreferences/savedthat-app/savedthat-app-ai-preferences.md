---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Attempt to reverse-engineer, scrape, or abuse our API or infrastructure.
  agent_onboarding:
    stance: prohibited
    text: Use automated tools to create accounts or save videos in bulk beyond normal usage.
  agent_purchases:
    stance: conditional
    text: We may suspend automated or commercial use, such as scripts or reselling transcripts, after telling you why.
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: https://savedthat.app/llms.txt
    x-probed: https://savedthat.app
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
name: savedthat-app
provenance_date: '2026-11-10'
provider_name: savedthat-app
provider_slug: savedthat-app
slug: savedthat-app-ai-preferences
source_date: '2026-11-10'
source_filename: savedthat-app-ai-preferences.yml
source_heading: AI Preferences
source_page: https://savedthat.app/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: savedthat-app\naid: savedthat-app\nurl: https://savedthat.app/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: Use automated tools to create accounts or save videos in bulk beyond normal usage.\nagent_actions:\n  stance: prohibited\n  text: Attempt to reverse-engineer, scrape, or abuse our API or infrastructure.\nagent_purchases:\n  stance: conditional\n  text: We may suspend automated or commercial use, such as scripts or reselling transcripts,\
  \ after telling you\n    why.\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://savedthat.app/llms.txt\n  x-probed: https://savedthat.app\n"
source_yaml_url: https://artifacts.apis.io/savedthat-app/ai-preferences/savedthat-app-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
- agent_purchases
summary_line: 3 quoted statements, read from savedthat-app's own page on 2026-11-10.
synthetic: false
tags:
- Video
- Artificial Intelligence
- Search
- Transcription
- Productivity
---
