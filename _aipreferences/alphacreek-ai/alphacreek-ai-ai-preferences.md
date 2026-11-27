---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: allowed
    text: Agent plans (Free, Pro, Team) license use of hosted MCP in Claude, Perplexity, and other agents.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: You may connect third-party LLM clients or agent platforms to our MCP server.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.alphacreek.ai
  train_ai:
    stance: prohibited
    text: Use the Service to build a competing retrieval product or to train generalized foundation models on our proprietary indexes or software, except as we expressly authorize in writing.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: AlphaCreek
provenance_date: '2026-11-09'
provider_name: AlphaCreek
provider_slug: alphacreek-ai
slug: alphacreek-ai-ai-preferences
source_date: '2026-11-09'
source_filename: alphacreek-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.alphacreek.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: AlphaCreek\naid: alphacreek-ai\nurl: https://www.alphacreek.ai/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Use the Service to build a competing retrieval product or to train generalized foundation models on our\n    proprietary indexes or software, except as we expressly authorize in writing.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: You may connect third-party LLM clients or agent platforms to our MCP server.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: allowed\n  text: Agent plans (Free, Pro, Team)\
  \ license use of hosted MCP in Claude, Perplexity, and other agents.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.alphacreek.ai\n"
source_yaml_url: https://artifacts.apis.io/alphacreek-ai/ai-preferences/alphacreek-ai-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from AlphaCreek's own page on 2026-11-09.
synthetic: false
tags:
- Finance
- Artificial Intelligence
- SEC
- Data
- MCP
---
