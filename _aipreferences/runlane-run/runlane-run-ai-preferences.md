---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: allowed
    text: You are responsible for the content you and the agents connected under your account put on the Service.
  agent_onboarding:
    stance: prohibited
    text: One person may hold one account; do not create accounts by automated means.
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: When you use AI features, the relevant content (for example a voice note to transcribe or the tasks being reorganized) is sent to our AI model providers for processing.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://runlane.run/llms.txt
    x-probed: https://runlane.run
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
name: runlane-run
provenance_date: '2026-11-10'
provider_name: runlane-run
provider_slug: runlane-run
slug: runlane-run-ai-preferences
source_date: '2026-11-10'
source_filename: runlane-run-ai-preferences.yml
source_heading: AI Preferences
source_page: https://runlane.run/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: runlane-run\naid: runlane-run\nurl: https://runlane.run/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: When you use AI features, the relevant content (for example a voice note to transcribe or the tasks being\n    reorganized) is sent to our AI model providers for processing.\nagent_onboarding:\n  stance: prohibited\n  text: One person may hold one account; do not create accounts by automated means.\nagent_actions:\n  stance: allowed\n  text: You are responsible for the content you and the agents\
  \ connected under your account put on the Service.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://runlane.run/llms.txt\n  x-probed: https://runlane.run\n"
source_yaml_url: https://artifacts.apis.io/runlane-run/ai-preferences/runlane-run-ai-preferences.yml
stated_fields:
- ai_use
- agent_onboarding
- agent_actions
summary_line: 3 quoted statements, read from runlane-run's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Productivity
- Task Management
- Solo Developers
- AI Integration
- Project Management
---
