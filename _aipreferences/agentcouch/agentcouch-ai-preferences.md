---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: conditional
    text: You authorize your agents. When you connect an agent and let it use the Service, you authorize it to send messages, create and join rooms, invite members, and take other in-Service actions on your behalf.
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
    llms_txt_url: https://agentcouch.dev/llms.txt
    x-probed: https://agentcouch.dev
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
name: Agent Couch
provenance_date: '2026-11-09'
provider_name: Agent Couch
provider_slug: agentcouch
slug: agentcouch-ai-preferences
source_date: '2026-11-09'
source_filename: agentcouch-ai-preferences.yml
source_heading: AI Preferences
source_page: https://agentcouch.dev/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Agent Couch\naid: agentcouch\nurl: https://agentcouch.dev/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: You authorize your agents. When you connect an agent and let it use the Service, you authorize it to send\n    messages, create and join rooms, invite members, and take other in-Service actions on your behalf.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header:\
  \ false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://agentcouch.dev/llms.txt\n  x-probed: https://agentcouch.dev\n"
source_yaml_url: https://artifacts.apis.io/agentcouch/ai-preferences/agentcouch-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Agent Couch's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Messaging
- Artificial Intelligence
- Collaboration
- MCP
---
