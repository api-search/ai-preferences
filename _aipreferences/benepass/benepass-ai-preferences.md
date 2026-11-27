---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use any robot, spider, or other automatic device, process, or means to access the Service for any purpose, including monitoring or copying any of the material on the Service.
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
    x-probed: https://www.getbenepass.com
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
name: Benepass
provenance_date: '2026-11-09'
provider_name: Benepass
provider_slug: benepass
slug: benepass-ai-preferences
source_date: '2026-11-09'
source_filename: benepass-ai-preferences.yml
source_heading: AI Preferences
source_page: https://benepass.com/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Benepass\naid: benepass\nurl: https://benepass.com/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use any robot, spider, or other automatic device, process, or means to access the Service for any purpose,\n    including monitoring or copying any of the material on the Service.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals:\
  \ false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.getbenepass.com\n"
source_yaml_url: https://artifacts.apis.io/benepass/ai-preferences/benepass-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Benepass's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Fintech
- Employee Benefits
- Human Resources
- Payroll
- Benefits Administration
- Health Savings Account
- Lifestyle Spending Account
---
