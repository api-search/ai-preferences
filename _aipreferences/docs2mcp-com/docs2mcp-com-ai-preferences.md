---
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
    stance: conditional
    text: 'We send text to OpenAI on two occasions: when we build the index, to generate the embeddings and extract the metadata that make search work, and each time a search runs'
  signals:
    ai_txt_url: null
    aipref_header: null
    content_signals: null
    llms_txt_url: null
    x-probed: https://docs2mcp.com
  train_ai:
    stance: prohibited
    text: We do not use your documents to train models of our own
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: docs2mcp-com
provenance_date: '2026-11-09'
provider_name: docs2mcp-com
provider_slug: docs2mcp-com
slug: docs2mcp-com-ai-preferences
source_date: '2026-11-09'
source_filename: docs2mcp-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://docs2mcp.com/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: docs2mcp-com\naid: docs2mcp-com\nurl: https://docs2mcp.com/terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We do not use your documents to train models of our own\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: 'We send text to OpenAI on two occasions: when we build the index, to generate the embeddings and extract\n    the metadata that make search work, and each time a search runs'\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\n\
  signals:\n  aipref_header: null\n  content_signals: null\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://docs2mcp.com\n"
source_yaml_url: https://artifacts.apis.io/docs2mcp-com/ai-preferences/docs2mcp-com-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
summary_line: 2 quoted statements, read from docs2mcp-com's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Document Management
- MCP
- Integration
- Cloud
---
