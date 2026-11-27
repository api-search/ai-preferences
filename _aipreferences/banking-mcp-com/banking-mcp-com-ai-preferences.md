---
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: automated requests beyond your assistants' use for your own purposes
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: BankingMCP makes your bank accounts available to AI assistants you connect yourself, using the Model Context Protocol (MCP).
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://banking-mcp.com/llms.txt
    x-probed: https://banking-mcp.com
  train_ai:
    stance: prohibited
    text: we do not sell it and do not use it for advertising or to train AI models.
  train_genai:
    stance: prohibited
    text: we do not sell it and do not use it for advertising or to train AI models.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Escher Consulting GmbH
provenance_date: '2026-11-09'
provider_name: Escher Consulting GmbH
provider_slug: banking-mcp-com
slug: banking-mcp-com-ai-preferences
source_date: '2026-11-09'
source_filename: banking-mcp-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://banking-mcp.com/en/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Escher Consulting GmbH\naid: banking-mcp-com\nurl: https://banking-mcp.com/en/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: we do not sell it and do not use it for advertising or to train AI models.\ntrain_genai:\n  stance: prohibited\n  text: we do not sell it and do not use it for advertising or to train AI models.\nai_use:\n  stance: allowed\n  text: BankingMCP makes your bank accounts available to AI assistants you connect yourself, using the Model Context\n    Protocol (MCP).\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text:\
  \ automated requests beyond your assistants' use for your own purposes\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://banking-mcp.com/llms.txt\n  x-probed: https://banking-mcp.com\n"
source_yaml_url: https://artifacts.apis.io/banking-mcp-com/ai-preferences/banking-mcp-com-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
- agent_actions
summary_line: 4 quoted statements, read from Escher Consulting GmbH's own page on 2026-11-09.
synthetic: false
tags:
- Banking
- Artificial Intelligence
- Finance
- Open Banking
- MCP
- Europe
---
