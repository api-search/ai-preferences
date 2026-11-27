---
api_specs:
- filename: egrul-org-openapi-generated.yml
  format: yaml
  label: egrul-org API
  slug: egrul-org-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/egrul-org/openapi/_ae-authored/egrul-org-openapi-generated.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Действия, выполненные ИИ-агентом от имени пользователя через такое подключение, считаются действиями самого пользователя и учитываются в рамках лимитов его тарифа.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: Сервис может подключаться к ИИ-приложениям (ChatGPT, Claude, Gemini, Perplexity, Grok и др.) как MCP-коннектор по инициативе пользователя
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://egrul.org/llms.txt
    x-probed: https://egrul.org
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
name: egrul-org
provenance_date: '2026-11-09'
provider_name: egrul-org
provider_slug: egrul-org
slug: egrul-org-ai-preferences
source_date: '2026-11-09'
source_filename: egrul-org-ai-preferences.yml
source_heading: AI Preferences
source_page: https://egrul.org/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: egrul-org\naid: egrul-org\nurl: https://egrul.org/terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Сервис может подключаться к ИИ-приложениям (ChatGPT, Claude, Gemini, Perplexity, Grok и др.) как MCP-коннектор\n    по инициативе пользователя\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Действия, выполненные ИИ-агентом от имени пользователя через такое подключение, считаются действиями самого\n    пользователя и учитываются в рамках лимитов\
  \ его тарифа.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://egrul.org/llms.txt\n  x-probed: https://egrul.org\n"
source_yaml_url: https://artifacts.apis.io/egrul-org/ai-preferences/egrul-org-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from egrul-org's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Finance
- Government
- Data
- Russia
---
