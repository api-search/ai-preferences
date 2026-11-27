---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use any robot, spider, or other automatic device, process, or means to access Service for any purpose, including monitoring or copying any of the material on Service.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: All published usages of A.I. generated content must be labelled as a "deep fake".
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: null
    x-probed: https://101soundboards.com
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
name: 101 Soundboards
provenance_date: '2026-11-09'
provider_name: 101 Soundboards
provider_slug: 101soundboards-com
slug: 101soundboards-com-ai-preferences
source_date: '2026-11-09'
source_filename: 101soundboards-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.101soundboards.com/pages/terms_and_privacy#terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: 101 Soundboards\naid: 101soundboards-com\nurl: https://www.101soundboards.com/pages/terms_and_privacy#terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: All published usages of A.I. generated content must be labelled as a \"deep fake\".\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use any robot, spider, or other automatic device, process, or means to access Service for any purpose, including\n    monitoring or copying any of the material\
  \ on Service.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://101soundboards.com\n"
source_yaml_url: https://artifacts.apis.io/101soundboards-com/ai-preferences/101soundboards-com-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from 101 Soundboards's own page on 2026-11-09.
synthetic: false
tags:
- Audio
- soundboard
- Free
- Text-to-Speech
- Community
---
