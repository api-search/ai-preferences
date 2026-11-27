---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Not access or use the Service, or any process, whether automated or manual, to capture data or content from the Service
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
    x-probed: https://www.nasdaq.com
  train_ai:
    stance: prohibited
    text: You agree not to use, copy, or extract any part of the Content, including but not limited to text, images, data, code, databases, directories content, and information or materials (including associated metadata) for the purpose of training, coding or development of artificial intelligence systems, machine learning models
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Calypso Workstation
provenance_date: '2026-11-09'
provider_name: Calypso Workstation
provider_slug: calypso-workstation
slug: calypso-workstation-ai-preferences
source_date: '2026-11-09'
source_filename: calypso-workstation-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.nasdaq.com/legal
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Calypso Workstation\naid: calypso-workstation\nurl: https://www.nasdaq.com/legal\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: You agree not to use, copy, or extract any part of the Content, including but not limited to text, images,\n    data, code, databases, directories content, and information or materials (including associated metadata) for\n    the purpose of training, coding or development of artificial intelligence systems, machine learning models\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n\
  \  text: null\nagent_actions:\n  stance: prohibited\n  text: Not access or use the Service, or any process, whether automated or manual, to capture data or content from\n    the Service\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.nasdaq.com\n"
source_yaml_url: https://artifacts.apis.io/calypso-workstation/ai-preferences/calypso-workstation-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Calypso Workstation's own page on 2026-11-09.
synthetic: false
tags:
- Capital Markets
- Financial Technology
- Market Data
- Portfolio Management
- Risk Management
- Trading
---
