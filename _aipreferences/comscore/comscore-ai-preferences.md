---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use any software, tool, data, device or other mechanism to navigate or search the System other than the search engine provided by us or generally available browsers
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
    llms_txt_url: null
    x-probed: https://www.comscore.com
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
name: Comscore
provenance_date: '2026-11-09'
provider_name: Comscore
provider_slug: comscore
slug: comscore-ai-preferences
source_date: '2026-11-09'
source_filename: comscore-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.comscore.com/About/Terms-of-Service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Comscore\naid: comscore\nurl: https://www.comscore.com/About/Terms-of-Service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use any software, tool, data, device or other mechanism to navigate or search the System other than the\n    search engine provided by us or generally available browsers\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals:\
  \ false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.comscore.com\n"
source_yaml_url: https://artifacts.apis.io/comscore/ai-preferences/comscore-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Comscore's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Cloud Saas
- Media Measurement
- Audience Analytics
- Advertising
- Programmatic
- Streaming
- Cross-Platform Measurement
---
