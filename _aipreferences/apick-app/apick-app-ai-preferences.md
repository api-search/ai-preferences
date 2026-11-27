---
api_specs:
- filename: apick-app-openapi-generated.yml
  format: yaml
  label: apick-app API
  slug: apick-app-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apick-app/openapi/_ae-authored/apick-app-openapi-generated.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: conditional
    text: 자동화된 도구나 허용되지 않은 경로를 통해 악의적, 반복적으로 서비스에 과도한 요청을 보내거나 서비스에 장애를 유발할 위험이 있다고 판단되는 경우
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
    llms_txt_url: https://apick.app/llms.txt
    x-probed: https://apick.app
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
name: apick-app
provenance_date: '2026-11-09'
provider_name: apick-app
provider_slug: apick-app
slug: apick-app-ai-preferences
source_date: '2026-11-09'
source_filename: apick-app-ai-preferences.yml
source_heading: AI Preferences
source_page: https://apick.app/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: apick-app\naid: apick-app\nurl: https://apick.app/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: 자동화된 도구나 허용되지 않은 경로를 통해 악의적, 반복적으로 서비스에 과도한 요청을 보내거나 서비스에 장애를 유발할 위험이 있다고 판단되는 경우\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://apick.app/llms.txt\n  x-probed: https://apick.app\n"
source_yaml_url: https://artifacts.apis.io/apick-app/ai-preferences/apick-app-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from apick-app's own page on 2026-11-09.
synthetic: false
tags:
- Korean
- Platform
- Data
- Services
---
