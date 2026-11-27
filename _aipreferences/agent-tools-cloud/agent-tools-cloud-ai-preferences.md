---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: allowed
    text: You may search, query, and use the directory and its public API and MCP endpoints freely, including from automated agents.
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
    content_signals: false
    llms_txt_url: https://agent-tools.cloud/llms.txt
    x-probed: https://agent-tools.cloud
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
name: Agent Tools
provenance_date: '2026-11-09'
provider_name: Agent Tools
provider_slug: agent-tools-cloud
slug: agent-tools-cloud-ai-preferences
source_date: '2026-11-09'
source_filename: agent-tools-cloud-ai-preferences.yml
source_heading: AI Preferences
source_page: https://agent-tools.cloud/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Agent Tools\naid: agent-tools-cloud\nurl: https://agent-tools.cloud/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: allowed\n  text: You may search, query, and use the directory and its public API and MCP endpoints freely, including from\n    automated agents.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://agent-tools.cloud/llms.txt\n\
  \  x-probed: https://agent-tools.cloud\n"
source_yaml_url: https://artifacts.apis.io/agent-tools-cloud/ai-preferences/agent-tools-cloud-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Agent Tools's own page on 2026-11-09.
synthetic: false
tags:
- Discovery
- Directory
- x402
- MCP
- A2A
---
