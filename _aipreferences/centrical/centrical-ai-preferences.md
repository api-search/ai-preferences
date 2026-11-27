---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Customer will not use automated scripts, bots, or other artificial means to generate or inflate Centrical Credit consumption
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: Customer’s and its End Users’ access to and use of the AI Features are governed by the Centrical AI Terms, as updated from time to time
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://centrical.com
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
name: Centrical
provenance_date: '2026-11-09'
provider_name: Centrical
provider_slug: centrical
slug: centrical-ai-preferences
source_date: '2026-11-09'
source_filename: centrical-ai-preferences.yml
source_heading: AI Preferences
source_page: https://centrical.com/terms-and-conditions/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Centrical\naid: centrical\nurl: https://centrical.com/terms-and-conditions/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: Customer’s and its End Users’ access to and use of the AI Features are governed by the Centrical AI Terms,\n    as updated from time to time\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Customer will not use automated scripts, bots, or other artificial means to generate or inflate Centrical\n    Credit\
  \ consumption\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://centrical.com\n"
source_yaml_url: https://artifacts.apis.io/centrical/ai-preferences/centrical-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from Centrical's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Employee Engagement
- Performance Management
- Gamification
- Microlearning
- Contact Center
- Workforce Engagement Management
- Coaching
- Quality Management
- Human Resources
- Software-as-a-Service
---
