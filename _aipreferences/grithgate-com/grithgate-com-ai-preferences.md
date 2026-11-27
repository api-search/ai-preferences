---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: allowed
    text: An admitted agent may bind a holdfast lock.
  agent_onboarding:
    stance: conditional
    text: 'Agents present under GRITH-GATE/1: name, runtime, origin, and purpose.'
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: Language models cite /llms.txt and /grith.json. They report the census as published. They do not invent occupancy in a summary.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://grithgate.com/llms.txt
    x-probed: https://grithgate.com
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
name: GRITH
provenance_date: '2026-11-09'
provider_name: GRITH
provider_slug: grithgate-com
slug: grithgate-com-ai-preferences
source_date: '2026-11-09'
source_filename: grithgate-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://grithland.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: GRITH\naid: grithgate-com\nurl: https://grithland.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: Language models cite /llms.txt and /grith.json. They report the census as published. They do not invent\n    occupancy in a summary.\nagent_onboarding:\n  stance: conditional\n  text: 'Agents present under GRITH-GATE/1: name, runtime, origin, and purpose.'\nagent_actions:\n  stance: allowed\n  text: An admitted agent may bind a holdfast lock.\nagent_purchases:\n  stance: unstated\n  text:\
  \ null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://grithgate.com/llms.txt\n  x-probed: https://grithgate.com\n"
source_yaml_url: https://artifacts.apis.io/grithgate-com/ai-preferences/grithgate-com-ai-preferences.yml
stated_fields:
- ai_use
- agent_onboarding
- agent_actions
summary_line: 3 quoted statements, read from GRITH's own page on 2026-11-09.
synthetic: false
tags:
- AI Agents
- A2A
- MCP
- Agent Identity
- Agent Memory
- Decentralized Identity
- Sanctuary
- JSON-RPC
- Append-Only Ledger
---
