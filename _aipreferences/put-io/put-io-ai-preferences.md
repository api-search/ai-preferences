---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Don't use automated tools to access, extract or index anything you're not allowed to.
  agent_onboarding:
    stance: conditional
    text: Don't create accounts with unauthorised automation, a false identity or fraud.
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
    llms_txt_url: https://put.io/llms.txt
    x-probed: https://put.io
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
name: put.io
provenance_date: '2026-11-10'
provider_name: put.io
provider_slug: put-io
slug: put-io-ai-preferences
source_date: '2026-11-10'
source_filename: put-io-ai-preferences.yml
source_heading: AI Preferences
source_page: https://put.io/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: put.io\naid: put-io\nurl: https://put.io/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: conditional\n  text: Don't create accounts with unauthorised automation, a false identity or fraud.\nagent_actions:\n  stance: conditional\n  text: Don't use automated tools to access, extract or index anything you're not allowed to.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n\
  \  llms_txt_url: https://put.io/llms.txt\n  x-probed: https://put.io\n"
source_yaml_url: https://artifacts.apis.io/put-io/ai-preferences/put-io-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
summary_line: 2 quoted statements, read from put.io's own page on 2026-11-10.
synthetic: false
tags:
- Cloud Storage
- Media Streaming
- File Management
- Automation
---
