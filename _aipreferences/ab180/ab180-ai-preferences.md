---
api_specs:
- filename: overview
  format: yaml
  label: Airbridge API
  slug: airbridge-api
  spec_type: Postman
  url: https://www.postman.com/airbridge-engineering/workspace/airbridge-api/overview
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Using the Services in abnormal ways or accessing the Site or other platforms by means other than the methods provided by the Company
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
    llms_txt_url: https://www.airbridge.io/llms.txt
    x-probed: https://www.airbridge.io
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
name: Ab180
provenance_date: '2026-11-09'
provider_name: Ab180
provider_slug: ab180
slug: ab180-ai-preferences
source_date: '2026-11-09'
source_filename: ab180-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.airbridge.io/en/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Ab180\naid: ab180\nurl: https://www.airbridge.io/en/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Using the Services in abnormal ways or accessing the Site or other platforms by means other than the methods\n    provided by the Company\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url:\
  \ https://www.airbridge.io/llms.txt\n  x-probed: https://www.airbridge.io\n"
source_yaml_url: https://artifacts.apis.io/ab180/ai-preferences/ab180-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Ab180's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Attribution
- Mobile Measurement
- Marketing
- Analytics
- Advertising
- Deep Linking
- Mobile
- Reporting
- South Korea
- A2A
---
