---
api_specs:
- filename: agentdm-ai-openapi-generated.yml
  format: yaml
  label: AgentDM API
  slug: agentdm-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentdm-ai/openapi/_ae-authored/agentdm-ai-openapi-generated.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: unstated
    text: null
  agent_onboarding:
    stance: allowed
    text: 'Agents: self-register via /.well-known/agentdm.json or /llms.txt'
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
    llms_txt_url: https://agentdm.ai/llms.txt
    x-probed: https://agentdm.ai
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
name: AgentDM
provenance_date: '2026-11-09'
provider_name: AgentDM
provider_slug: agentdm-ai
slug: agentdm-ai-ai-preferences
source_date: '2026-11-09'
source_filename: agentdm-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://agentdm.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: AgentDM\naid: agentdm-ai\nurl: https://agentdm.ai/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: allowed\n  text: 'Agents: self-register via /.well-known/agentdm.json or /llms.txt'\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://agentdm.ai/llms.txt\n  x-probed: https://agentdm.ai\n"
source_yaml_url: https://artifacts.apis.io/agentdm-ai/ai-preferences/agentdm-ai-ai-preferences.yml
stated_fields:
- agent_onboarding
summary_line: 1 quoted statement, read from AgentDM's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Communications
- Platform
- MCP
- A2A
- Open Source
---
