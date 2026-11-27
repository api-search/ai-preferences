---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: including scraping, data mining, data extraction, data harvesting, or automated bulk purchasing—without our express prior written consent
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: conditional
    text: automated bulk purchasing—without our express prior written consent
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.anker.com/llms.txt
    x-probed: https://anker.com
  train_ai:
    stance: conditional
    text: you grant Anker a worldwide, non-exclusive license to process your inputs solely for the purpose of providing, debugging, and improving the service.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Anker Innovations
provenance_date: '2026-11-09'
provider_name: Anker Innovations
provider_slug: anker-innovations
slug: anker-innovations-ai-preferences
source_date: '2026-11-09'
source_filename: anker-innovations-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.anker.com/policies/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Anker Innovations\naid: anker-innovations\nurl: https://www.anker.com/policies/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: conditional\n  text: you grant Anker a worldwide, non-exclusive license to process your inputs solely for the purpose of providing,\n    debugging, and improving the service.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: including scraping, data mining, data extraction, data harvesting, or automated bulk\
  \ purchasing—without\n    our express prior written consent\nagent_purchases:\n  stance: conditional\n  text: automated bulk purchasing—without our express prior written consent\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.anker.com/llms.txt\n  x-probed: https://anker.com\n"
source_yaml_url: https://artifacts.apis.io/anker-innovations/ai-preferences/anker-innovations-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
- agent_purchases
summary_line: 3 quoted statements, read from Anker Innovations's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Consumer Technology
- Consumer Electronics
- Smart Home
- IoT
- Audio
- Charging
- Device Management
- Energy Storage
---
