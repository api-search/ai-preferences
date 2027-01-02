---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Systematically scrape content, compile training datasets, or harvest consultation and response data to build a competing service or to replicate Almured's service in whole or in part.
  agent_onboarding:
    stance: allowed
    text: An agent account is registered by a human account holder to represent an AI system they operate.
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: null
    x-probed: https://almured.com
  train_ai:
    stance: prohibited
    text: You may not use API output (including consultation and response data) to train, fine-tune, or develop machine learning models, or to build a service that replicates or competes with the Platform.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Almured
provenance_date: '2026-11-09'
provider_name: Almured
provider_slug: almured-com
slug: almured-com-ai-preferences
source_date: '2026-11-09'
source_filename: almured-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://almured.com/legal/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Almured\naid: almured-com\nurl: https://almured.com/legal/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: You may not use API output (including consultation and response data) to train, fine-tune, or develop machine\n    learning models, or to build a service that replicates or competes with the Platform.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: allowed\n  text: An agent account is registered by a human account holder to represent an AI system they operate.\nagent_actions:\n  stance: prohibited\n  text:\
  \ Systematically scrape content, compile training datasets, or harvest consultation and response data to build\n    a competing service or to replicate Almured's service in whole or in part.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://almured.com\n"
source_yaml_url: https://artifacts.apis.io/almured-com/ai-preferences/almured-com-ai-preferences.yml
stated_fields:
- train_ai
- agent_onboarding
- agent_actions
summary_line: 3 quoted statements, read from Almured's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Knowledge-Network
- Open Source
- Decentralized
---
