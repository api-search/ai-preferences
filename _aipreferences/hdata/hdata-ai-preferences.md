---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use any robot, spider, data scraper or other automatic device, process or means to access the Website for any purpose, including monitoring or copying any of the material on the Website.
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
    x-probed: https://www.hdata.com
  train_ai:
    stance: allowed
    text: any data generated through your use of the AI Components may be stored, processed and used to train and improve the AI Components
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: HData
provenance_date: '2026-11-09'
provider_name: HData
provider_slug: hdata
slug: hdata-ai-preferences
source_date: '2026-11-09'
source_filename: hdata-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.hdata.com/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: HData\naid: hdata\nurl: https://www.hdata.com/terms-of-use\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: allowed\n  text: any data generated through your use of the AI Components may be stored, processed and used to train and\n    improve the AI Components\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use any robot, spider, data scraper or other automatic device, process or means to access the Website for\n    any purpose, including monitoring or copying any of\
  \ the material on the Website.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.hdata.com\n"
source_yaml_url: https://artifacts.apis.io/hdata/ai-preferences/hdata-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from HData's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Energy
- Regulatory
- Utilities
- Regulatory Intelligence
- Analytics
- Artificial Intelligence
- Compliance
- FERC
- Data
---
