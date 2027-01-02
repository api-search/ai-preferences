---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: 검증된 검색·AI 로봇의 방문을 환영합니다
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: 검색엔진과 AI 서비스가 보임 페이지를 색인·요약·인용하고 출처(보임과 해당 페이지 주소)를 밝히는 일
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: https://boim.io/llms.txt
    x-probed: https://boim.io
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
name: 보임 (BOIM)
provenance_date: '2026-11-09'
provider_name: 보임 (BOIM)
provider_slug: boim-io
slug: boim-io-ai-preferences
source_date: '2026-11-09'
source_filename: boim-io-ai-preferences.yml
source_heading: AI Preferences
source_page: https://boim.io/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: 보임 (BOIM)\naid: boim-io\nurl: https://boim.io/terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: 검색엔진과 AI 서비스가 보임 페이지를 색인·요약·인용하고 출처(보임과 해당 페이지 주소)를 밝히는 일\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: 검증된 검색·AI 로봇의 방문을 환영합니다\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://boim.io/llms.txt\n  x-probed: https://boim.io\n"
source_yaml_url: https://artifacts.apis.io/boim-io/ai-preferences/boim-io-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from 보임 (BOIM)'s own page on 2026-11-09.
synthetic: false
tags:
- Korean
- Business Directory
- Artificial Intelligence
- Free Registration
- Data Portal
---
