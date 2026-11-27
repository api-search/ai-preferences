---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: 서비스를 자동화된 방법(크롤러, 스크립트 등)으로 대량 수집하거나, 서비스의 운영을 방해하거나, 보안 장치를 우회하는 행위
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: prohibited
    text: AI 비서가 회원 대신 문의나 조사를 진행하더라도, 회원의 확인과 승인 없이 회원의 이름으로 계약을 체결하거나 외부에 자동으로 발주하지 않습니다.
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://bidon.kr/llms.txt
    x-probed: https://bidon.kr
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
name: 비드온 BIDON
provenance_date: '2026-11-09'
provider_name: 비드온 BIDON
provider_slug: bidon-kr
slug: bidon-kr-ai-preferences
source_date: '2026-11-09'
source_filename: bidon-kr-ai-preferences.yml
source_heading: AI Preferences
source_page: https://bidon.kr/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: 비드온 BIDON\naid: bidon-kr\nurl: https://bidon.kr/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: 서비스를 자동화된 방법(크롤러, 스크립트 등)으로 대량 수집하거나, 서비스의 운영을 방해하거나, 보안 장치를 우회하는 행위\nagent_purchases:\n  stance: prohibited\n  text: AI 비서가 회원 대신 문의나 조사를 진행하더라도, 회원의 확인과 승인 없이 회원의 이름으로 계약을 체결하거나 외부에 자동으로 발주하지 않습니다.\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url:\
  \ https://bidon.kr/llms.txt\n  x-probed: https://bidon.kr\n"
source_yaml_url: https://artifacts.apis.io/bidon-kr/ai-preferences/bidon-kr-ai-preferences.yml
stated_fields:
- agent_actions
- agent_purchases
summary_line: 2 quoted statements, read from 비드온 BIDON's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Procurement
- Marketplace
- Free
---
