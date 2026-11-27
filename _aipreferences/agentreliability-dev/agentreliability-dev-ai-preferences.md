---
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: allowed
    text: The MCP endpoint at https://agentreliability.dev/mcp , the JSON APIs and the text surfaces are open, anonymous and read-only.
  agent_onboarding:
    stance: allowed
    text: free to read, with no account and no sign-up.
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: Quoting it in an answer, training on it, indexing it and citing it are all permitted on those terms
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://agentreliability.dev/llms.txt
    x-probed: https://agentreliability.dev
  train_ai:
    stance: allowed
    text: Quoting it in an answer, training on it, indexing it and citing it are all permitted on those terms
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Agent Reliability
provenance_date: '2026-11-09'
provider_name: Agent Reliability
provider_slug: agentreliability-dev
slug: agentreliability-dev-ai-preferences
source_date: '2026-11-09'
source_filename: agentreliability-dev-ai-preferences.yml
source_heading: AI Preferences
source_page: https://agentreliability.dev/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Agent Reliability\naid: agentreliability-dev\nurl: https://agentreliability.dev/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: allowed\n  text: Quoting it in an answer, training on it, indexing it and citing it are all permitted on those terms\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Quoting it in an answer, training on it, indexing it and citing it are all permitted on those terms\nagent_onboarding:\n  stance: allowed\n  text: free to read, with no account and no sign-up.\nagent_actions:\n  stance: allowed\n  text: The MCP endpoint at https://agentreliability.dev/mcp\
  \ , the JSON APIs and the text surfaces are open, anonymous\n    and read-only.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://agentreliability.dev/llms.txt\n  x-probed: https://agentreliability.dev\n"
source_yaml_url: https://artifacts.apis.io/agentreliability-dev/ai-preferences/agentreliability-dev-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_onboarding
- agent_actions
summary_line: 4 quoted statements, read from Agent Reliability's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Agents
- Reliability
- Benchmarking
- Testing
---
