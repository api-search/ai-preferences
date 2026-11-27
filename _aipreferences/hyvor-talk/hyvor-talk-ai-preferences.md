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
    stance: conditional
    text: Hyvor Talk employs Machine Learning and Large Language Models to automatically detect and remove spam comments, subject to individual website settings.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://hyvor.com/llms.txt
    x-probed: https://hyvor.com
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
name: Hyvor Talk
provenance_date: '2026-11-09'
provider_name: Hyvor Talk
provider_slug: hyvor-talk
slug: hyvor-talk-ai-preferences
source_date: '2026-11-09'
source_filename: hyvor-talk-ai-preferences.yml
source_heading: AI Preferences
source_page: https://hyvor.com/talk/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Hyvor Talk\naid: hyvor-talk\nurl: https://hyvor.com/talk/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: Hyvor Talk employs Machine Learning and Large Language Models to automatically detect and remove spam comments,\n    subject to individual website settings.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n\
  \  llms_txt_url: https://hyvor.com/llms.txt\n  x-probed: https://hyvor.com\n"
source_yaml_url: https://artifacts.apis.io/hyvor-talk/ai-preferences/hyvor-talk-ai-preferences.yml
stated_fields:
- ai_use
summary_line: 1 quoted statement, read from Hyvor Talk's own page on 2026-11-09.
synthetic: false
tags:
- Comments
- Platform
- Software-as-a-Service
- Engagement
- Privacy
---
