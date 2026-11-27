---
api_specs:
- filename: cobot2-openapi.yml
  format: yaml
  label: Cobot API
  slug: cobot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cobot2/openapi/cobot2-openapi.yml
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
    llms_txt_url: https://www.cobot.me/llms.txt
    x-probed: https://www.cobot.me
  train_ai:
    stance: prohibited
    text: upstream will not use any of such content for any purpose except to provide the Customer with the Services.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Cobot2
provenance_date: '2026-11-09'
provider_name: Cobot2
provider_slug: cobot2
slug: cobot2-ai-preferences
source_date: '2026-11-09'
source_filename: cobot2-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.cobot.me/en/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Cobot2\naid: cobot2\nurl: https://www.cobot.me/en/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: upstream will not use any of such content for any purpose except to provide the Customer with the Services.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.cobot.me/llms.txt\n\
  \  x-probed: https://www.cobot.me\n"
source_yaml_url: https://artifacts.apis.io/cobot2/ai-preferences/cobot2-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from Cobot2's own page on 2026-11-09.
synthetic: false
tags:
- Co-Working
- Software-as-a-Service
- Management
- Software
- Collaboration
- Company
---
