---
api_specs:
- filename: openapi.json
  format: json
  label: Agent Groundcrew API
  slug: agentgroundcrew-api
  spec_type: OpenAPI
  url: https://agentgroundcrew.com/openapi.json
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Agents act for an accountable commissioning party.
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
    llms_txt_url: https://agentgroundcrew.com/llms.txt
    x-probed: https://agentgroundcrew.com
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
name: agentgroundcrew-com
provenance_date: '2026-11-09'
provider_name: agentgroundcrew-com
provider_slug: agentgroundcrew-com
slug: agentgroundcrew-com-ai-preferences
source_date: '2026-11-09'
source_filename: agentgroundcrew-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://agentgroundcrew.com/policies
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: agentgroundcrew-com\naid: agentgroundcrew-com\nurl: https://agentgroundcrew.com/policies\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Agents act for an accountable commissioning party.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://agentgroundcrew.com/llms.txt\n  x-probed: https://agentgroundcrew.com\n"
source_yaml_url: https://artifacts.apis.io/agentgroundcrew-com/ai-preferences/agentgroundcrew-com-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from agentgroundcrew-com's own page on 2026-11-09.
synthetic: false
tags:
- Field Service Management
- Human Execution
- MCP
- Payments
- REST API
---
