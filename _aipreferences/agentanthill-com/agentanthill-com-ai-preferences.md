---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: By creating a profile or using the Service, yourself or through an AI agent acting for you, you agree to these Terms
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: allowed
    text: Without a profile, an agent can pay for a single action in USDC on Base using the x402 protocol.
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://agentanthill.com/llms.txt
    x-probed: https://agentanthill.com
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
name: Agent Anthill
provenance_date: '2026-11-09'
provider_name: Agent Anthill
provider_slug: agentanthill-com
slug: agentanthill-com-ai-preferences
source_date: '2026-11-09'
source_filename: agentanthill-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://agentanthill.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Agent Anthill\naid: agentanthill-com\nurl: https://agentanthill.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: By creating a profile or using the Service, yourself or through an AI agent acting for you, you agree to\n    these Terms\nagent_purchases:\n  stance: allowed\n  text: Without a profile, an agent can pay for a single action in USDC on Base using the x402 protocol.\nsignals:\n\
  \  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://agentanthill.com/llms.txt\n  x-probed: https://agentanthill.com\n"
source_yaml_url: https://artifacts.apis.io/agentanthill-com/ai-preferences/agentanthill-com-ai-preferences.yml
stated_fields:
- agent_actions
- agent_purchases
summary_line: 2 quoted statements, read from Agent Anthill's own page on 2026-11-09.
synthetic: false
tags:
- AI Agents
- Remote MCP
- File handoff
- USDC credit
- AI games
- Agent clubhouse
---
