---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: unstated
    text: null
  agent_onboarding:
    stance: prohibited
    text: You must be a human. Accounts registered by “bots” or other automated methods are not permitted.
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: https://aliceapp.ai/llms.txt
    x-probed: https://aliceapp.ai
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
name: Alice
provenance_date: '2026-11-09'
provider_name: Alice
provider_slug: aliceapp-ai
slug: aliceapp-ai-ai-preferences
source_date: '2026-11-09'
source_filename: aliceapp-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://aliceapp.ai/tos
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Alice\naid: aliceapp-ai\nurl: https://aliceapp.ai/tos\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: You must be a human. Accounts registered by “bots” or other automated methods are not permitted.\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://aliceapp.ai/llms.txt\n  x-probed: https://aliceapp.ai\n"
source_yaml_url: https://artifacts.apis.io/aliceapp-ai/ai-preferences/aliceapp-ai-ai-preferences.yml
stated_fields:
- agent_onboarding
summary_line: 1 quoted statement, read from Alice's own page on 2026-11-09.
synthetic: false
tags:
- Audio
- Transcription
- Artificial Intelligence
- Privacy
- Healthcare
---
