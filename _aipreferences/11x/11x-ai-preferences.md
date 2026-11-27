---
claim_count: 2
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
    llms_txt_url: https://www.11x.ai/llms.txt
    x-probed: https://www.11x.ai
  train_ai:
    stance: prohibited
    text: 11x shall not use any Customer Data to train any artificial intelligence or machine learning models.
  train_genai:
    stance: prohibited
    text: 11x shall not use any Customer Data to train any artificial intelligence or machine learning models.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: 11x
provenance_date: '2026-11-09'
provider_name: 11x
provider_slug: 11x
slug: 11x-ai-preferences
source_date: '2026-11-09'
source_filename: 11x-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.11x.ai/legal/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: 11x\naid: 11x\nurl: https://www.11x.ai/legal/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: 11x shall not use any Customer Data to train any artificial intelligence or machine learning models.\ntrain_genai:\n  stance: prohibited\n  text: 11x shall not use any Customer Data to train any artificial intelligence or machine learning models.\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals:\
  \ false\n  ai_txt_url: null\n  llms_txt_url: https://www.11x.ai/llms.txt\n  x-probed: https://www.11x.ai\n"
source_yaml_url: https://artifacts.apis.io/11x/ai-preferences/11x-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
summary_line: 2 quoted statements, read from 11x's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- AI Agents
- Sales
- Sales Automation
- Lead Generation
- Conversational AI
- Voice
- CRM
- Go-To-Market
- A2A
---
