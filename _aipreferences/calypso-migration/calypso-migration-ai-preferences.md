---
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Not access or use the Service, or any process, whether automated or manual, to capture data or content from the Service
  agent_onboarding:
    stance: prohibited
    text: you must be a natural person at least 18 years of age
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
    text: for the purpose of training, coding or development of artificial intelligence systems, machine learning models
  train_genai:
    stance: allowed
    text: Nasdaq reserves the right to reproduce and/or otherwise use posted content in any manner for purposes of training artificial intelligence technologies to generate text or other output
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Calypso Migration
provenance_date: '2026-11-09'
provider_name: Calypso Migration
provider_slug: calypso-migration
slug: calypso-migration-ai-preferences
source_date: '2026-11-09'
source_filename: calypso-migration-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.nasdaq.com/legal
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Calypso Migration\naid: calypso-migration\nurl: https://www.nasdaq.com/legal\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: for the purpose of training, coding or development of artificial intelligence systems, machine learning\n    models\ntrain_genai:\n  stance: allowed\n  text: Nasdaq reserves the right to reproduce and/or otherwise use posted content in any manner for purposes of\n    training artificial intelligence technologies to generate text or other output\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: you must be a natural person\
  \ at least 18 years of age\nagent_actions:\n  stance: prohibited\n  text: Not access or use the Service, or any process, whether automated or manual, to capture data or content from\n    the Service\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.nasdaq.com\n"
source_yaml_url: https://artifacts.apis.io/calypso-migration/ai-preferences/calypso-migration-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_onboarding
- agent_actions
summary_line: 4 quoted statements, read from Calypso Migration's own page on 2026-11-09.
synthetic: false
tags:
- Capital Markets
- Data Migration
- Financial Technology
- Migration
- Trading
---
