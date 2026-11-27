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
    stance: allowed
    text: Certain features of the Service Provider Solution may use generative artificial intelligence or similar technologies
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: null
    x-probed: https://chasi.ai
  train_ai:
    stance: conditional
    text: to develop and train models and algorithms used in the Services and other offerings of Service Provider.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Chasi
provenance_date: '2026-11-09'
provider_name: Chasi
provider_slug: chasi
slug: chasi-ai-preferences
source_date: '2026-11-09'
source_filename: chasi-ai-preferences.yml
source_heading: AI Preferences
source_page: https://chasi.ai/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Chasi\naid: chasi\nurl: https://chasi.ai/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: to develop and train models and algorithms used in the Services and other offerings of Service Provider.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Certain features of the Service Provider Solution may use generative artificial intelligence or similar\n    technologies\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header:\
  \ false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://chasi.ai\n"
source_yaml_url: https://artifacts.apis.io/chasi/ai-preferences/chasi-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
summary_line: 2 quoted statements, read from Chasi's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- AI Agents
- Equipment
- Equipment Rental
- Equipment Dealers
- Sales Automation
- Vertical AI
- CRM
---
