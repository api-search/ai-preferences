---
api_specs:
- filename: ubtech-subscriptions-api-openapi.yml
  format: yaml
  label: UBTech Subscriptions API
  slug: ubtech-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ubtech/openapi/ubtech-subscriptions-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You should not use any method not provided by this website (including but not limited to unauthorized use of algorithm programs and other automatic or manual tools) to obtain, copy, or even monitor any content of this website;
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
    x-probed: https://ubtrobot.com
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
name: UBTech
provenance_date: '2026-11-10'
provider_name: UBTech
provider_slug: ubtech
slug: ubtech-ai-preferences
source_date: '2026-11-10'
source_filename: ubtech-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.ubtrobot.com/en/privacy/term-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: UBTech\naid: ubtech\nurl: https://www.ubtrobot.com/en/privacy/term-of-use\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: You should not use any method not provided by this website (including but not limited to unauthorized use\n    of algorithm programs and other automatic or manual tools) to obtain, copy, or even monitor any content of this\n    website;\nagent_purchases:\n  stance: unstated\n\
  \  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://ubtrobot.com\n"
source_yaml_url: https://artifacts.apis.io/ubtech/ai-preferences/ubtech-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from UBTech's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Robotics
- Humanoid Robots
- Education Technology
- Artificial Intelligence
- Consumer Electronics
- Service Robots
---
