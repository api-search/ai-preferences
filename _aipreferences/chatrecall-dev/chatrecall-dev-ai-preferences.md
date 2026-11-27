---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: no attempts to access other tenants' data, probe or overload the service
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
    llms_txt_url: https://chatrecall.dev/llms.txt
    x-probed: https://chatrecall.dev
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
name: chat-recall
provenance_date: '2026-11-09'
provider_name: chat-recall
provider_slug: chatrecall-dev
slug: chatrecall-dev-ai-preferences
source_date: '2026-11-09'
source_filename: chatrecall-dev-ai-preferences.yml
source_heading: AI Preferences
source_page: https://chatrecall.dev/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: chat-recall\naid: chatrecall-dev\nurl: https://chatrecall.dev/terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: no attempts to access other tenants' data, probe or overload the service\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://chatrecall.dev/llms.txt\n  x-probed: https://chatrecall.dev\n"
source_yaml_url: https://artifacts.apis.io/chatrecall-dev/ai-preferences/chatrecall-dev-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from chat-recall's own page on 2026-11-09.
synthetic: false
tags:
- Company
- AI Coding Assistants
- Developer Tools
- MCP
- Memory
- Search
- Secret Scanning
- Self-Hosted
- Open Source
---
