---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: allowed
    text: They are read-only, except the MCP submit_listing tool, which files a public suggestion for review like the submit form.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: You may call them from your own applications and from assistant platforms (including Claude, ChatGPT, Grok, and Meta Muse) under ordinary fair use.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://agentswitchboard.dev/llms.txt
    x-probed: https://agentswitchboard.dev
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
name: Agent Switchboard
provenance_date: '2026-11-09'
provider_name: Agent Switchboard
provider_slug: agentswitchboard-dev
slug: agentswitchboard-dev-ai-preferences
source_date: '2026-11-09'
source_filename: agentswitchboard-dev-ai-preferences.yml
source_heading: AI Preferences
source_page: https://agentswitchboard.dev/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Agent Switchboard\naid: agentswitchboard-dev\nurl: https://agentswitchboard.dev/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: You may call them from your own applications and from assistant platforms (including Claude, ChatGPT, Grok,\n    and Meta Muse) under ordinary fair use.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: allowed\n  text: They are read-only, except the MCP submit_listing tool, which files a public suggestion for review like\n    the submit\
  \ form.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://agentswitchboard.dev/llms.txt\n  x-probed: https://agentswitchboard.dev\n"
source_yaml_url: https://artifacts.apis.io/agentswitchboard-dev/ai-preferences/agentswitchboard-dev-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from Agent Switchboard's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Directory
- Agents
- MCP
- OpenAPI
- Company
---
