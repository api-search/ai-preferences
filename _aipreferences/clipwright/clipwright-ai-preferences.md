---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: allowed
    text: 'The Service is agent-native: it is designed to be called by AI agents and their operators through a REST API, an MCP server, and a command-line client'
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: Your script or brief, and any reference images you supply, are processed by automated systems, including third-party AI services.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://clipwright.io/llms.txt
    x-probed: https://clipwright.io
  train_ai:
    stance: allowed
    text: A license to use the content you submit as references to operate, improve and develop our services, including developing and training our models and creative methods
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Clipwright
provenance_date: '2026-11-09'
provider_name: Clipwright
provider_slug: clipwright
slug: clipwright-ai-preferences
source_date: '2026-11-09'
source_filename: clipwright-ai-preferences.yml
source_heading: AI Preferences
source_page: https://clipwright.io/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Clipwright\naid: clipwright\nurl: https://clipwright.io/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: allowed\n  text: A license to use the content you submit as references to operate, improve and develop our services, including\n    developing and training our models and creative methods\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Your script or brief, and any reference images you supply, are processed by automated systems, including\n    third-party AI services.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: allowed\n  text:\
  \ 'The Service is agent-native: it is designed to be called by AI agents and their operators through a REST\n    API, an MCP server, and a command-line client'\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://clipwright.io/llms.txt\n  x-probed: https://clipwright.io\n"
source_yaml_url: https://artifacts.apis.io/clipwright/ai-preferences/clipwright-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Clipwright's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Video
- UGC
- Automation
---
