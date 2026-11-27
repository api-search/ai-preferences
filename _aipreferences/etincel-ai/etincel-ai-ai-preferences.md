---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Don't attempt to reverse-engineer, scrape, or overload the MCP endpoint or web app.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: exposes that style to Claude, Cursor, ChatGPT, or any other MCP client you connect.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://etincel.ai/llms.txt
    x-probed: https://etincel.ai
  train_ai:
    stance: conditional
    text: Don't use Étincel to train a style from writing you don't have the rights to use
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Étincel
provenance_date: '2026-11-09'
provider_name: Étincel
provider_slug: etincel-ai
slug: etincel-ai-ai-preferences
source_date: '2026-11-09'
source_filename: etincel-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://etincel.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Étincel\naid: etincel-ai\nurl: https://etincel.ai/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: Don't use Étincel to train a style from writing you don't have the rights to use\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: exposes that style to Claude, Cursor, ChatGPT, or any other MCP client you connect.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Don't attempt to reverse-engineer, scrape, or overload the MCP endpoint or web app.\nagent_purchases:\n  stance: unstated\n  text: null\n\
  signals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://etincel.ai/llms.txt\n  x-probed: https://etincel.ai\n"
source_yaml_url: https://artifacts.apis.io/etincel-ai/ai-preferences/etincel-ai-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Étincel's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- MCP
- Writing
- Voice
- Claude
---
