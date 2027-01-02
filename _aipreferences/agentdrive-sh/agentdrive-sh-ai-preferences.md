---
api_specs:
- filename: agentdrive-sh-openapi-generated.yml
  format: yaml
  label: AgentDrive API
  slug: agentdrive-sh-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentdrive-sh/openapi/_ae-authored/agentdrive-sh-openapi-generated.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: unstated
    text: null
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
    content_signals: true
    llms_txt_url: https://agentdrive.sh/llms.txt
    x-probed: https://agentdrive.sh
  train_ai:
    stance: prohibited
    text: We do not train models on Your Content.
  train_genai:
    stance: prohibited
    text: We do not train models on Your Content.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: AgentDrive
provenance_date: '2026-11-09'
provider_name: AgentDrive
provider_slug: agentdrive-sh
slug: agentdrive-sh-ai-preferences
source_date: '2026-11-09'
source_filename: agentdrive-sh-ai-preferences.yml
source_heading: AI Preferences
source_page: https://agentdrive.sh/legal/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: AgentDrive\naid: agentdrive-sh\nurl: https://agentdrive.sh/legal/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We do not train models on Your Content.\ntrain_genai:\n  stance: prohibited\n  text: We do not train models on Your Content.\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://agentdrive.sh/llms.txt\n  x-probed: https://agentdrive.sh\n"
source_yaml_url: https://artifacts.apis.io/agentdrive-sh/ai-preferences/agentdrive-sh-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
summary_line: 2 quoted statements, read from AgentDrive's own page on 2026-11-09.
synthetic: false
tags:
- Agent Drive
- Artificial Intelligence
- Multi-Agent
- Workspace
- Memory
- MCP
---
