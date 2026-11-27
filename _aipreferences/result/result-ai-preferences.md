---
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: conditional
    text: You’re responsible for what you ask it to do , and for actions it takes in your accounts on other websites.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: conditional
    text: Sensitive steps are yours. For sign-ins, payments, and CAPTCHAs, the agent hands the page to you.
  ai_use:
    stance: conditional
    text: You give us permission to store, process, and send it (including to AI model providers) only to run Result for you, as the Privacy Policy describes.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://result.dev
  train_ai:
    stance: prohibited
    text: We don’t use it to train AI models.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Result
provenance_date: '2026-11-10'
provider_name: Result
provider_slug: result
slug: result-ai-preferences
source_date: '2026-11-10'
source_filename: result-ai-preferences.yml
source_heading: AI Preferences
source_page: https://result.dev/tos
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Result\naid: result\nurl: https://result.dev/tos\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We don’t use it to train AI models.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: You give us permission to store, process, and send it (including to AI model providers) only to run Result\n    for you, as the Privacy Policy describes.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: You’re responsible for what you ask it to do , and for actions it takes in your accounts on other websites.\nagent_purchases:\n\
  \  stance: conditional\n  text: Sensitive steps are yours. For sign-ins, payments, and CAPTCHAs, the agent hands the page to you.\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://result.dev\n"
source_yaml_url: https://artifacts.apis.io/result/ai-preferences/result-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
- agent_purchases
summary_line: 4 quoted statements, read from Result's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Business Operations
- Software-as-a-Service
- Entrepreneurship
- Payments
- Marketing
- No-Code
- Startups
- Artificial Intelligence
- Backend-as-a-Service
- MCP
- Agents
- Database
- Authentication
- Storage
- Serverless
- Real-Time
---
