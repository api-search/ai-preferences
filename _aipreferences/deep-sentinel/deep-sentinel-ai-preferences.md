---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: access any content on the Services through any technology or means other than those provided or authorized by the Services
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
    llms_txt_url: https://www.deepsentinel.com/llms.txt
    x-probed: https://www.deepsentinel.com
  train_ai:
    stance: allowed
    text: By using the Deep Sentinel Products and Services, You grant a worldwide, transferrable, irrevocable license to Deep Sentinel to use such Data to deliver and improve the Deep Sentinel Products and Services and for marketing and training purposes.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Deep Sentinel
provenance_date: '2026-11-09'
provider_name: Deep Sentinel
provider_slug: deep-sentinel
slug: deep-sentinel-ai-preferences
source_date: '2026-11-09'
source_filename: deep-sentinel-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.deepsentinel.com/end-user-terms-of-service/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Deep Sentinel\naid: deep-sentinel\nurl: https://www.deepsentinel.com/end-user-terms-of-service/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: allowed\n  text: By using the Deep Sentinel Products and Services, You grant a worldwide, transferrable, irrevocable license\n    to Deep Sentinel to use such Data to deliver and improve the Deep Sentinel Products and Services and for marketing\n    and training purposes.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n\
  \  text: access any content on the Services through any technology or means other than those provided or authorized\n    by the Services\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.deepsentinel.com/llms.txt\n  x-probed: https://www.deepsentinel.com\n"
source_yaml_url: https://artifacts.apis.io/deep-sentinel/ai-preferences/deep-sentinel-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Deep Sentinel's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Security
- Physical Security
- Video Surveillance
- Home Security
- Artificial Intelligence
- Computer Vision
- Monitoring
- IoT
- Commerce
---
