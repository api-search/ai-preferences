---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: conditional
    text: The Customer shall not, and shall not permit any third party to, make any automated use of the Services that imposes an unreasonable or disproportionately large load on the infrastructure.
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
    llms_txt_url: null
    x-probed: https://mcpmanager.ai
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
name: MCP Manager
provenance_date: '2026-11-10'
provider_name: MCP Manager
provider_slug: mcp-manager
slug: mcp-manager-ai-preferences
source_date: '2026-11-10'
source_filename: mcp-manager-ai-preferences.yml
source_heading: AI Preferences
source_page: https://mcpmanager.ai/terms-of-use/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: MCP Manager\naid: mcp-manager\nurl: https://mcpmanager.ai/terms-of-use/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: The Customer shall not, and shall not permit any third party to, make any automated use of the Services\n    that imposes an unreasonable or disproportionately large load on the infrastructure.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n\
  \  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://mcpmanager.ai\n"
source_yaml_url: https://artifacts.apis.io/mcp-manager/ai-preferences/mcp-manager-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from MCP Manager's own page on 2026-11-10.
synthetic: false
tags:
- Company
- MCP
- AI Governance
- API Gateway
- Security
- Observability
- DLP
- Identity
- RBAC
- Enterprise
---
