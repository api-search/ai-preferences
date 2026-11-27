---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: 회원은 회사의 서비스를 제공하는 시스템(서버 등)에 자동화 프로그램을 이용하여 접속하거나 접근 권한을 넘어서는 접속을 시도하거나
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
    llms_txt_url: https://www.hyundai.com/llms.txt
    x-probed: https://www.hyundai.com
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
name: Hyundai
provenance_date: '2026-11-09'
provider_name: Hyundai
provider_slug: hyundai
slug: hyundai-ai-preferences
source_date: '2026-11-09'
source_filename: hyundai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://developers.hyundai.com/web/v1/hyundai/terms_of_use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Hyundai\naid: hyundai\nurl: https://developers.hyundai.com/web/v1/hyundai/terms_of_use\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: 회원은 회사의 서비스를 제공하는 시스템(서버 등)에 자동화 프로그램을 이용하여 접속하거나 접근 권한을 넘어서는 접속을 시도하거나\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.hyundai.com/llms.txt\n  x-probed:\
  \ https://www.hyundai.com\n"
source_yaml_url: https://artifacts.apis.io/hyundai/ai-preferences/hyundai-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Hyundai's own page on 2026-11-09.
synthetic: false
tags:
- Automobiles
- Cars
- Connected Vehicles
- Mobility
- Vehicles
- Automotive
- Telematics
- Electric Vehicles
- Vehicle Data
- South Korea
---
