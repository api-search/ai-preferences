---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use any robot, spider, or other automatic device, process, or means to access the Service for any purpose, including monitoring or copying any of the material on the Service.
  agent_onboarding:
    stance: prohibited
    text: Accounts may only be set up by the individual that is the subject of the account, and who is of the age of majority.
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
    llms_txt_url: https://www.healthjoy.com/llms.txt
    x-probed: https://www.healthjoy.com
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
name: HealthJoy
provenance_date: '2026-11-09'
provider_name: HealthJoy
provider_slug: healthjoy
slug: healthjoy-ai-preferences
source_date: '2026-11-09'
source_filename: healthjoy-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.healthjoy.com/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: HealthJoy\naid: healthjoy\nurl: https://www.healthjoy.com/terms-of-use\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: Accounts may only be set up by the individual that is the subject of the account, and who is of the age\n    of majority.\nagent_actions:\n  stance: prohibited\n  text: Use any robot, spider, or other automatic device, process, or means to access the Service for any purpose,\n    including monitoring or copying\
  \ any of the material on the Service.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.healthjoy.com/llms.txt\n  x-probed: https://www.healthjoy.com\n"
source_yaml_url: https://artifacts.apis.io/healthjoy/ai-preferences/healthjoy-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
summary_line: 2 quoted statements, read from HealthJoy's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Health
- Healthcare
- Employee Benefits
- Benefits Administration
- Health Insurance
- Healthcare Navigation
- Human Resources
- Insurance
- Artificial Intelligence
- HIPAA
- Cost Containment
---
