---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: unstated
    text: null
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
    x-probed: https://7ai.com
  train_ai:
    stance: prohibited
    text: Customer Data and Output Data will not be provided to any third party for purposes of training any their artificial intelligence models or systems.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: 7AI
provenance_date: '2026-11-09'
provider_name: 7AI
provider_slug: 7ai
slug: 7ai-ai-preferences
source_date: '2026-11-09'
source_filename: 7ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://7ai.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: 7AI\naid: 7ai\nurl: https://7ai.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Customer Data and Output Data will not be provided to any third party for purposes of training any their\n    artificial intelligence models or systems.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n\
  \  x-probed: https://7ai.com\n"
source_yaml_url: https://artifacts.apis.io/7ai/ai-preferences/7ai-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from 7AI's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Cybersecurity
- Security
- Artificial Intelligence
- AI Agents
- Agentic Security
- Security Operations
- SOC
- Threat Detection
- Incident Response
---
