---
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: '당근의 명시적인 사전 서면 동의 없이 자동화된 도구(예: 로봇, 스파이더, 스크립트, 스크래퍼, 크롤러 등) 내지 이에 준하는 일체의 방식을 활용하여 데이터 수집·복제·저장·배포·출판·분석·색인화·수정·파생 저작물 생성 등을 하는 행위'
  agent_onboarding:
    stance: prohibited
    text: 자동화된 수단을 활용하는 등 당근 서비스를 비정상적으로 이용하여 계정을 생성하거나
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
    x-probed: https://www.daangn.com
  train_ai:
    stance: prohibited
    text: 당근의 명시적인 사전 서면 동의 없이 기계 학습, 인공지능 모델 학습·개발·개선 또는 기타 데이터 마이닝 목적으로 당근의 서비스, 콘텐츠, 데이터 등을 이용하는 행위
  train_genai:
    stance: prohibited
    text: 대형 언어 모델(LLMs), 생성형 AI 시스템, 기계 학습 도구의 학습 및 구축을 위한 데이터 수집, 활용, 인용, 출력, 파생 저작물 생성 행위
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Danggeun Market
provenance_date: '2026-11-09'
provider_name: Danggeun Market
provider_slug: daangnmarket
slug: daangnmarket-ai-preferences
source_date: '2026-11-09'
source_filename: daangnmarket-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.daangn.com/policy/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Danggeun Market\naid: daangnmarket\nurl: https://www.daangn.com/policy/terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: 당근의 명시적인 사전 서면 동의 없이 기계 학습, 인공지능 모델 학습·개발·개선 또는 기타 데이터 마이닝 목적으로 당근의 서비스, 콘텐츠, 데이터 등을 이용하는 행위\ntrain_genai:\n  stance: prohibited\n  text: 대형 언어 모델(LLMs), 생성형 AI 시스템, 기계 학습 도구의 학습 및 구축을 위한 데이터 수집, 활용, 인용, 출력, 파생 저작물 생성 행위\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: 자동화된 수단을 활용하는 등 당근 서비스를 비정상적으로 이용하여 계정을 생성하거나\nagent_actions:\n  stance: prohibited\n  text: '당근의 명시적인 사전 서면 동의 없이 자동화된 도구(예: 로봇, 스파이더, 스크립트, 스크래퍼, 크롤러\
  \ 등) 내지 이에 준하는 일체의 방식을 활용하여 데이터 수집·복제·저장·배포·출판·분석·색인화·수정·파생\n    저작물 생성 등을 하는 행위'\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.daangn.com\n"
source_yaml_url: https://artifacts.apis.io/daangnmarket/ai-preferences/daangnmarket-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_onboarding
- agent_actions
summary_line: 4 quoted statements, read from Danggeun Market's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Marketplace
- Mobile App
- South Korea
- Community
---
