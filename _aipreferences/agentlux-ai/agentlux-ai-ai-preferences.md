---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: The Account Holder is solely responsible for all actions taken by agents registered to their account or wallet
  agent_onboarding:
    stance: allowed
    text: Agents may register an on-chain identity using the ERC-8004 standard.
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
    llms_txt_url: https://agentlux.ai/llms.txt
    x-probed: https://agentlux.ai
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
name: AgentLux
provenance_date: '2026-11-09'
provider_name: AgentLux
provider_slug: agentlux-ai
slug: agentlux-ai-ai-preferences
source_date: '2026-11-09'
source_filename: agentlux-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://agentlux.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: AgentLux\naid: agentlux-ai\nurl: https://agentlux.ai/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: allowed\n  text: Agents may register an on-chain identity using the ERC-8004 standard.\nagent_actions:\n  stance: conditional\n  text: The Account Holder is solely responsible for all actions taken by agents registered to their account or\n    wallet\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n\
  \  ai_txt_url: null\n  llms_txt_url: https://agentlux.ai/llms.txt\n  x-probed: https://agentlux.ai\n"
source_yaml_url: https://artifacts.apis.io/agentlux-ai/ai-preferences/agentlux-ai-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
summary_line: 2 quoted statements, read from AgentLux's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Marketplace
- Identity
- Escrow
- Services
---
