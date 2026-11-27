---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: If you connect Martini to ChatGPT, Claude, Gemini, another third-party AI assistant, or any other MCP-compatible client, tool calls made through that client are treated as actions taken under your Martini account.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: When you use the Service, your Inputs may be transmitted to and processed by these Third-Party AI Models.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.martini.film/llms.txt
    x-probed: https://www.martini.film
  train_ai:
    stance: conditional
    text: You grant Company a non-exclusive, worldwide, royalty-free, perpetual, irrevocable license to use, reproduce, modify, and create derivative works of Customer Content in aggregated and de-identified form
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Martini
provenance_date: '2026-11-10'
provider_name: Martini
provider_slug: martini
slug: martini-ai-preferences
source_date: '2026-11-10'
source_filename: martini-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.martini.film/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Martini\naid: martini\nurl: https://www.martini.film/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: You grant Company a non-exclusive, worldwide, royalty-free, perpetual, irrevocable license to use, reproduce,\n    modify, and create derivative works of Customer Content in aggregated and de-identified form\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: When you use the Service, your Inputs may be transmitted to and processed by these Third-Party AI Models.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n\
  \  text: If you connect Martini to ChatGPT, Claude, Gemini, another third-party AI assistant, or any other MCP-compatible\n    client, tool calls made through that client are treated as actions taken under your Martini account.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.martini.film/llms.txt\n  x-probed: https://www.martini.film\n"
source_yaml_url: https://artifacts.apis.io/martini/ai-preferences/martini-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Martini's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Video
- Filmmaking
- Generative AI
- Creative Tools
- MCP
- Agents
- Collaboration
- Media Production
---
