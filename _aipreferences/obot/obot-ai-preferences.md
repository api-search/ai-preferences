---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Customer is solely responsible for the actions, decisions, and outputs of any AI agents, models, or automated processes that it creates, configures, deploys, or instructs using the Software.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: Customer agrees to comply with any applicable AI Feature restrictions described in the Documentation.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://obot.ai/llms.txt
    x-probed: https://obot.ai
  train_ai:
    stance: conditional
    text: 'Customer grants Obot AI a nonexclusive, worldwide, royalty-free right to reproduce, display, adapt, modify, transmit, distribute and otherwise use the Customer Data: (a) solely for the purpose of providing the Software and Professional Services under this Agreement;'
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Obot
provenance_date: '2026-11-10'
provider_name: Obot
provider_slug: obot
slug: obot-ai-preferences
source_date: '2026-11-10'
source_filename: obot-ai-preferences.yml
source_heading: AI Preferences
source_page: https://obot.ai/terms-of-use/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Obot\naid: obot\nurl: https://obot.ai/terms-of-use/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: 'Customer grants Obot AI a nonexclusive, worldwide, royalty-free right to reproduce, display, adapt, modify,\n    transmit, distribute and otherwise use the Customer Data: (a) solely for the purpose of providing the Software\n    and Professional Services under this Agreement;'\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: Customer agrees to comply with any applicable AI Feature restrictions described in the Documentation.\nagent_onboarding:\n\
  \  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Customer is solely responsible for the actions, decisions, and outputs of any AI agents, models, or automated\n    processes that it creates, configures, deploys, or instructs using the Software.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://obot.ai/llms.txt\n  x-probed: https://obot.ai\n"
source_yaml_url: https://artifacts.apis.io/obot/ai-preferences/obot-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Obot's own page on 2026-11-10.
synthetic: false
tags:
- Company
- MCP
- AI Agents
- MCP Gateway
- Open Source
- Agent Governance
- Access Control
- Developer Tools
---
