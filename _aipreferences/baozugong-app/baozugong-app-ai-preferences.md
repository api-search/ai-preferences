---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: once you explicitly enable writes in the app (off by default)
  agent_onboarding:
    stance: conditional
    text: MCP / API access is via an API key or OAuth token.
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: lets you use your own AI agent (Codex / Claude Code / Claude Desktop, etc.) to read that data
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://baozugong.app/llms.txt
    x-probed: https://baozugong.app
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
name: 包租公
provenance_date: '2026-11-09'
provider_name: 包租公
provider_slug: baozugong-app
slug: baozugong-app-ai-preferences
source_date: '2026-11-09'
source_filename: baozugong-app-ai-preferences.yml
source_heading: AI Preferences
source_page: https://baozugong.app/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: 包租公\naid: baozugong-app\nurl: https://baozugong.app/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: lets you use your own AI agent (Codex / Claude Code / Claude Desktop, etc.) to read that data\nagent_onboarding:\n  stance: conditional\n  text: MCP / API access is via an API key or OAuth token.\nagent_actions:\n  stance: conditional\n  text: once you explicitly enable writes in the app (off by default)\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals:\
  \ false\n  ai_txt_url: null\n  llms_txt_url: https://baozugong.app/llms.txt\n  x-probed: https://baozugong.app\n"
source_yaml_url: https://artifacts.apis.io/baozugong-app/ai-preferences/baozugong-app-ai-preferences.yml
stated_fields:
- ai_use
- agent_onboarding
- agent_actions
summary_line: 3 quoted statements, read from 包租公's own page on 2026-11-09.
synthetic: false
tags:
- Finance
- Investing
- Artificial Intelligence
- Options
- US-Stocks
---
