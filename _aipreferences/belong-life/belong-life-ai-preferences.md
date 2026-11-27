---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: including using any robot, spider, site search or retrieval application, or other manual or automatic device or process to retrieve, index, or data-mine
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: to provide automated AI-generated responses
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://belong.life
  train_ai:
    stance: allowed
    text: we may use the Content of your conversations conducted using the AI Health Mentor Service as well as the related metadata of the AI Health Mentor Service usage in order to train our AI models, improve our Services, and create new Services
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Belong.Life
provenance_date: '2026-11-09'
provider_name: Belong.Life
provider_slug: belong-life
slug: belong-life-ai-preferences
source_date: '2026-11-09'
source_filename: belong-life-ai-preferences.yml
source_heading: AI Preferences
source_page: https://belong.life/terms-of-service/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Belong.Life\naid: belong-life\nurl: https://belong.life/terms-of-service/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: allowed\n  text: we may use the Content of your conversations conducted using the AI Health Mentor Service as well as the\n    related metadata of the AI Health Mentor Service usage in order to train our AI models, improve our Services,\n    and create new Services\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: to provide automated AI-generated responses\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance:\
  \ prohibited\n  text: including using any robot, spider, site search or retrieval application, or other manual or automatic device\n    or process to retrieve, index, or data-mine\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://belong.life\n"
source_yaml_url: https://artifacts.apis.io/belong-life/ai-preferences/belong-life-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Belong.Life's own page on 2026-11-09.
synthetic: false
tags:
- Health
- Artificial Intelligence
- Patient Engagement
- Digital Health
- Company
---
