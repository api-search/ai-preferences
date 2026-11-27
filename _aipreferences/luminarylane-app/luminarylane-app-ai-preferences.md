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
    content_signals: true
    llms_txt_url: https://luminarylane.app/llms.txt
    x-probed: https://luminarylane.app
  train_ai:
    stance: conditional
    text: By default, Luminary Lane may store and use brand inputs, interactions, and generated work to improve its services and AI capabilities.
  train_genai:
    stance: conditional
    text: For qualifying engagements, we may agree no-training restrictions or specific data-use limits in writing before onboarding.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Luminary Lane
provenance_date: '2026-11-10'
provider_name: Luminary Lane
provider_slug: luminarylane-app
slug: luminarylane-app-ai-preferences
source_date: '2026-11-10'
source_filename: luminarylane-app-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.luminarylane.app/terms-of-use/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Luminary Lane\naid: luminarylane-app\nurl: https://www.luminarylane.app/terms-of-use/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: By default, Luminary Lane may store and use brand inputs, interactions, and generated work to improve its\n    services and AI capabilities.\ntrain_genai:\n  stance: conditional\n  text: For qualifying engagements, we may agree no-training restrictions or specific data-use limits in writing\n    before onboarding.\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text:\
  \ null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://luminarylane.app/llms.txt\n  x-probed: https://luminarylane.app\n"
source_yaml_url: https://artifacts.apis.io/luminarylane-app/ai-preferences/luminarylane-app-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
summary_line: 2 quoted statements, read from Luminary Lane's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Marketing
- Marketing Automation
- AI Agents
- Agent-Native
- MCP
- A2A
- Brand Management
- Content Generation
- Campaign Management
- Social Media
- Software-as-a-Service
---
