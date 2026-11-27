---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: allowed
    text: 이용자 또는 이용자를 대신하는 AI 클라이언트가 요청한 텍스트를 원문 그대로 저장하고
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: 기본 설정에서 임베딩은 OpenRouter, 자동 분류는 Google Gemini를 사용할 수 있습니다.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://asrmemory.com/llms.txt
    x-probed: https://asrmemory.com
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
name: ASR Memory
provenance_date: '2026-11-09'
provider_name: ASR Memory
provider_slug: asrmemory-com
slug: asrmemory-com-ai-preferences
source_date: '2026-11-09'
source_filename: asrmemory-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://asrmemory.com/terms.html
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: ASR Memory\naid: asrmemory-com\nurl: https://asrmemory.com/terms.html\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: 기본 설정에서 임베딩은 OpenRouter, 자동 분류는 Google Gemini를 사용할 수 있습니다.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: allowed\n  text: 이용자 또는 이용자를 대신하는 AI 클라이언트가 요청한 텍스트를 원문 그대로 저장하고\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://asrmemory.com/llms.txt\n\
  \  x-probed: https://asrmemory.com\n"
source_yaml_url: https://artifacts.apis.io/asrmemory-com/ai-preferences/asrmemory-com-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from ASR Memory's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Memory
- MCP
- Servers
- Collaboration
---
