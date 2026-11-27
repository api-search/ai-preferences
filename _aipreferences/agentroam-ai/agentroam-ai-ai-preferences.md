---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Agent traffic is rate-limited and logged for abuse prevention.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: allowed
    text: An order placed by an agent is treated as an order by the person or entity operating that agent, who accepts these terms and is responsible for the agent’s confirmations, the delivery email it provides, and the payment.
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://agentroam.ai/llms.txt
    x-probed: https://agentroam.ai
  train_ai:
    stance: unstated
    text: null
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: AgentRoam.ai
provenance_date: '2026-11-09'
provider_name: AgentRoam.ai
provider_slug: agentroam-ai
slug: agentroam-ai-ai-preferences
source_date: '2026-11-09'
source_filename: agentroam-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://agentroam.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: AgentRoam.ai\naid: agentroam-ai\nurl: https://agentroam.ai/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Agent traffic is rate-limited and logged for abuse prevention.\nagent_purchases:\n  stance: allowed\n  text: An order placed by an agent is treated as an order by the person or entity operating that agent, who accepts\n    these terms and is responsible for the agent’s confirmations,\
  \ the delivery email it provides, and the payment.\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://agentroam.ai/llms.txt\n  x-probed: https://agentroam.ai\n"
source_yaml_url: https://artifacts.apis.io/agentroam-ai/ai-preferences/agentroam-ai-ai-preferences.yml
stated_fields:
- agent_actions
- agent_purchases
summary_line: 2 quoted statements, read from AgentRoam.ai's own page on 2026-11-09.
synthetic: false
tags:
- eSIM
- Travel Data
- AI Agents
- Mobile Connectivity
---
