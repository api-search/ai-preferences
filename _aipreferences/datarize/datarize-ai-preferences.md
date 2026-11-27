---
api_specs:
- filename: datarize-openapi-generated.yml
  format: yaml
  label: Datarize API
  slug: datarize-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datarize/openapi/_ae-authored/datarize-openapi-generated.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: 회사의 서비스, 기능, 성능 또는 기술적 요소 등을 모니터링·분석·역설계·모방 또는 무단 활용하려는 행위가 확인되거나 합리적으로 의심되는 경우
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
    llms_txt_url: https://www.datarize.ai/llms.txt
    x-probed: https://www.datarize.ai
  train_ai:
    stance: conditional
    text: '"회사"는 "고객 데이터"를 식별할 수 없는 형태로 가공(비식별화)하여 통계자료 작성, 서비스 개선, AI 모델 학습, 시장 분석 등에 활용할 수 있으며'
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Datarize
provenance_date: '2026-11-09'
provider_name: Datarize
provider_slug: datarize
slug: datarize-ai-preferences
source_date: '2026-11-09'
source_filename: datarize-ai-preferences.yml
source_heading: AI Preferences
source_page: https://policy.datarize.ai/ko/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Datarize\naid: datarize\nurl: https://policy.datarize.ai/ko/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: '\"회사\"는 \"고객 데이터\"를 식별할 수 없는 형태로 가공(비식별화)하여 통계자료 작성, 서비스 개선, AI 모델 학습, 시장 분석 등에 활용할 수 있으며'\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: 회사의 서비스, 기능, 성능 또는 기술적 요소 등을 모니터링·분석·역설계·모방 또는 무단 활용하려는 행위가 확인되거나 합리적으로 의심되는 경우\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n\
  \  ai_txt_url: null\n  llms_txt_url: https://www.datarize.ai/llms.txt\n  x-probed: https://www.datarize.ai\n"
source_yaml_url: https://artifacts.apis.io/datarize/ai-preferences/datarize-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Datarize's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Data Integration
- Analytics
- API Platform
- Enterprise
---
