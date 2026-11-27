---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: 자동화 수단, 크롤러, 스크래퍼, 봇 등을 이용해 회사의 허락 없이 대량 조회, 복제, 수집, 재판매하는 행위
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
    x-probed: https://bullbear.ninja
  train_ai:
    stance: conditional
    text: 회사의 사전 동의 없이 콘텐츠를 복제, 전송, 배포, 판매, 재라이선스, 데이터셋화, 2차적 저작물 작성 등에 사용할 수 없습니다.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Argos
provenance_date: '2026-11-09'
provider_name: Argos
provider_slug: bullbear-ninja
slug: bullbear-ninja-ai-preferences
source_date: '2026-11-09'
source_filename: bullbear-ninja-ai-preferences.yml
source_heading: AI Preferences
source_page: https://bullbear.ninja/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Argos\naid: bullbear-ninja\nurl: https://bullbear.ninja/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: 회사의 사전 동의 없이 콘텐츠를 복제, 전송, 배포, 판매, 재라이선스, 데이터셋화, 2차적 저작물 작성 등에 사용할 수 없습니다.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: 자동화 수단, 크롤러, 스크래퍼, 봇 등을 이용해 회사의 허락 없이 대량 조회, 복제, 수집, 재판매하는 행위\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n\
  \  x-probed: https://bullbear.ninja\n"
source_yaml_url: https://artifacts.apis.io/bullbear-ninja/ai-preferences/bullbear-ninja-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Argos's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Finance
- Data
- Analytics
- Korean
- Markets
---
