---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Unlimited means unlimited use by a person, or by an agent acting for that person, in the ordinary course of managing tax affairs.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: The Service provides AI-accessible retrieval of publicly available Australian Taxation Office information via the Model Context Protocol.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://ato-mcp.com.au/llms.txt
    x-probed: https://ato-mcp.com.au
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
name: Australian Tax MCP
provenance_date: '2026-11-09'
provider_name: Australian Tax MCP
provider_slug: ato-mcp-com-au
slug: ato-mcp-com-au-ai-preferences
source_date: '2026-11-09'
source_filename: ato-mcp-com-au-ai-preferences.yml
source_heading: AI Preferences
source_page: https://ato-mcp.com.au/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Australian Tax MCP\naid: ato-mcp-com-au\nurl: https://ato-mcp.com.au/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: The Service provides AI-accessible retrieval of publicly available Australian Taxation Office information\n    via the Model Context Protocol.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Unlimited means unlimited use by a person, or by an agent acting for that person, in the ordinary course\n    of managing tax affairs.\n\
  agent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://ato-mcp.com.au/llms.txt\n  x-probed: https://ato-mcp.com.au\n"
source_yaml_url: https://artifacts.apis.io/ato-mcp-com-au/ai-preferences/ato-mcp-com-au-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from Australian Tax MCP's own page on 2026-11-09.
synthetic: false
tags:
- Tax
- Artificial Intelligence
- Australia
- MCP
- Open Data
---
