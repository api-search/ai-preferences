---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Encore lets you connect compatible third-party apps and agents through an OAuth consent screen. The current connection scopes can allow the app to read studio work and to create or change content on your behalf.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: Some Encore features send selected project content to Anthropic for image analysis, assistance, or moderation.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://encorehq.co/llms.txt
    x-probed: https://encorehq.co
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
name: encorehq-co
provenance_date: '2026-11-09'
provider_name: encorehq-co
provider_slug: encorehq-co
slug: encorehq-co-ai-preferences
source_date: '2026-11-09'
source_filename: encorehq-co-ai-preferences.yml
source_heading: AI Preferences
source_page: https://encorehq.co/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: encorehq-co\naid: encorehq-co\nurl: https://encorehq.co/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Some Encore features send selected project content to Anthropic for image analysis, assistance, or moderation.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Encore lets you connect compatible third-party apps and agents through an OAuth consent screen. The current\n    connection scopes can allow the app to read studio work and to create\
  \ or change content on your behalf.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://encorehq.co/llms.txt\n  x-probed: https://encorehq.co\n"
source_yaml_url: https://artifacts.apis.io/encorehq-co/ai-preferences/encorehq-co-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from encorehq-co's own page on 2026-11-09.
synthetic: false
tags:
- Collaboration
- Feedback
- Design
- Product
- Software-as-a-Service
---
