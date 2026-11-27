---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You may not access the Services through automated means except as expressly permitted by FrameLane.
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
    llms_txt_url: https://framelane.io/llms.txt
    x-probed: https://framelane.io
  train_ai:
    stance: conditional
    text: FrameLane may use usage data and, where permitted, User Content in aggregated or de-identified form to operate, maintain, and improve the Services, including to develop and improve machine learning models.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: framelane-io
provenance_date: '2026-11-09'
provider_name: framelane-io
provider_slug: framelane-io
slug: framelane-io-ai-preferences
source_date: '2026-11-09'
source_filename: framelane-io-ai-preferences.yml
source_heading: AI Preferences
source_page: https://framelane.io/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: framelane-io\naid: framelane-io\nurl: https://framelane.io/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: FrameLane may use usage data and, where permitted, User Content in aggregated or de-identified form to operate,\n    maintain, and improve the Services, including to develop and improve machine learning models.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: You may not access the Services through automated means except as expressly\
  \ permitted by FrameLane.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://framelane.io/llms.txt\n  x-probed: https://framelane.io\n"
source_yaml_url: https://artifacts.apis.io/framelane-io/ai-preferences/framelane-io-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from framelane-io's own page on 2026-11-09.
synthetic: false
tags:
- Video Editing
- Rendering API
- AI Agents
- GPU Rendering
- Video Production
- SDK
---
