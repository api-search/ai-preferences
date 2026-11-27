---
api_specs:
- filename: apihubs-ru-default-api-openapi.yml
  format: yaml
  label: apihubs-ru Агент API
  slug: apihubs-ru-default-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apihubs-ru/openapi/apihubs-ru-default-api-openapi.yml
- filename: apihubs-ru-llm-api-openapi.yml
  format: yaml
  label: apihubs-ru LLM API
  slug: apihubs-ru-llm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apihubs-ru/openapi/apihubs-ru-llm-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: unstated
    text: null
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
    llms_txt_url: https://apihubs.ru/llms.txt
    x-probed: https://apihubs.ru
  train_ai:
    stance: prohibited
    text: Оператор не использует содержание Заданий и Результаты для обучения собственных моделей.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: apihubs-ru
provenance_date: '2026-11-09'
provider_name: apihubs-ru
provider_slug: apihubs-ru
slug: apihubs-ru-ai-preferences
source_date: '2026-11-09'
source_filename: apihubs-ru-ai-preferences.yml
source_heading: AI Preferences
source_page: https://apihubs.ru/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: apihubs-ru\naid: apihubs-ru\nurl: https://apihubs.ru/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Оператор не использует содержание Заданий и Результаты для обучения собственных моделей.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://apihubs.ru/llms.txt\n  x-probed: https://apihubs.ru\n"
source_yaml_url: https://artifacts.apis.io/apihubs-ru/ai-preferences/apihubs-ru-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from apihubs-ru's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Marketplace
- Russian
- Software-as-a-Service
---
