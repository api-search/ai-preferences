---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: EACH AI AGENT OPERATES SOLELY AT CUSTOMER’S DIRECTION AND UNDER CUSTOMER’S CONTROL, OVERSIGHT, AND DECISION MAKING AUTHORITY
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: Rapidfolio offers Customer the ability to access, use, and authorize certain generative artificial intelligence features as part of the Rapidfolio Services (“AI Services”)
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://rapidfolio.com/llms.txt
    x-probed: https://rapidfolio.com
  train_ai:
    stance: conditional
    text: Customer hereby grants Rapidfolio a non-exclusive, worldwide, royalty-free, right and license to use, host, reproduce, display, perform and modify the Customer Materials and Output for the purpose of hosting, operating, maintaining, providing, and improving the Rapidfolio Services
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Rapidfolio
provenance_date: '2026-11-10'
provider_name: Rapidfolio
provider_slug: rapidfolio
slug: rapidfolio-ai-preferences
source_date: '2026-11-10'
source_filename: rapidfolio-ai-preferences.yml
source_heading: AI Preferences
source_page: https://rapidfolio.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Rapidfolio\naid: rapidfolio\nurl: https://rapidfolio.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: Customer hereby grants Rapidfolio a non-exclusive, worldwide, royalty-free, right and license to use, host,\n    reproduce, display, perform and modify the Customer Materials and Output for the purpose of hosting, operating,\n    maintaining, providing, and improving the Rapidfolio Services\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Rapidfolio offers Customer the ability to access, use, and authorize certain generative artificial intelligence\n\
  \    features as part of the Rapidfolio Services (“AI Services”)\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: EACH AI AGENT OPERATES SOLELY AT CUSTOMER’S DIRECTION AND UNDER CUSTOMER’S CONTROL, OVERSIGHT, AND DECISION\n    MAKING AUTHORITY\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://rapidfolio.com/llms.txt\n  x-probed: https://rapidfolio.com\n"
source_yaml_url: https://artifacts.apis.io/rapidfolio/ai-preferences/rapidfolio-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Rapidfolio's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Financial Services
- Fintech
- Workflow Automation
- Artificial Intelligence
- Agents
- Compliance
- KYC
- Fraud Prevention
- Back Office
---
