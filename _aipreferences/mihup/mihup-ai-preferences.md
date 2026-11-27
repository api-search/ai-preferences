---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You will not access the Site through automated or non-human means, whether through a bot, script, or otherwise
  agent_onboarding:
    stance: prohibited
    text: creating user accounts by automated means or under false pretences.
  agent_purchases:
    stance: prohibited
    text: Use a buying agent or purchasing agent to make purchases on the Site.
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://mihup.ai/llms.txt
    x-probed: https://mihup.ai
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
name: Mihup
provenance_date: '2026-11-10'
provider_name: Mihup
provider_slug: mihup
slug: mihup-ai-preferences
source_date: '2026-11-10'
source_filename: mihup-ai-preferences.yml
source_heading: AI Preferences
source_page: https://mihup.ai/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Mihup\naid: mihup\nurl: https://mihup.ai/terms-of-use\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: creating user accounts by automated means or under false pretences.\nagent_actions:\n  stance: prohibited\n  text: You will not access the Site through automated or non-human means, whether through a bot, script, or otherwise\nagent_purchases:\n  stance: prohibited\n  text: Use a buying agent or purchasing agent to make purchases on the Site.\n\
  signals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://mihup.ai/llms.txt\n  x-probed: https://mihup.ai\n"
source_yaml_url: https://artifacts.apis.io/mihup/ai-preferences/mihup-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
- agent_purchases
summary_line: 3 quoted statements, read from Mihup's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Consumer
- Voice AI
- Speech Recognition
- Speech Analytics
- Conversational AI
- Contact Center
- Automotive
- Natural Language Understanding
- Text-to-Speech
---
