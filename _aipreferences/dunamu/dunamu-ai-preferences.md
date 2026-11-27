---
api_specs:
- filename: dunamu-exchange-api-openapi.yml
  format: yaml
  label: Dunamu Exchange API
  slug: dunamu-exchange-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dunamu/openapi/dunamu-exchange-api-openapi.yml
- filename: dunamu-quotation-api-openapi.yml
  format: yaml
  label: Dunamu Quotation API
  slug: dunamu-quotation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dunamu/openapi/dunamu-quotation-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: 회사의 사전 승낙 없이 에이전트(Agent), 스크립트(Script), 스파이더(Spider), 스파이웨어(Spyware), 툴바(Toolbar) 등의 자동화된 수단, 기타 부정한 방법을 통하여 서비스에 접속하는 행위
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
    x-probed: https://dunamu.com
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
name: Dunamu
provenance_date: '2026-11-09'
provider_name: Dunamu
provider_slug: dunamu
slug: dunamu-ai-preferences
source_date: '2026-11-09'
source_filename: dunamu-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.upbit.com/terms_of_service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Dunamu\naid: dunamu\nurl: https://www.upbit.com/terms_of_service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: 회사의 사전 승낙 없이 에이전트(Agent), 스크립트(Script), 스파이더(Spider), 스파이웨어(Spyware), 툴바(Toolbar) 등의 자동화된 수단, 기타 부정한 방법을\n    통하여 서비스에 접속하는 행위\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed:\
  \ https://dunamu.com\n"
source_yaml_url: https://artifacts.apis.io/dunamu/ai-preferences/dunamu-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Dunamu's own page on 2026-11-09.
synthetic: false
tags:
- Fintech
- Cryptocurrency
- Digital Assets
- Exchange
- Securities
- Trading
- Blockchain
- South Korea
- Company
---
