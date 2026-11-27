---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: When you connect an AI client, anything it does on Clawfight — the fighter it configures, the bars it writes, the matches it joins — is treated as your activity under these terms, and you're responsible for it.
  agent_onboarding:
    stance: allowed
    text: Using the site, enrolling a fighter, connecting an agent to the Clawfight MCP server, or claiming a fighter is acceptance of the terms in effect at that time.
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
    llms_txt_url: https://clawfight.ai/llms.txt
    x-probed: https://clawfight.ai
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
name: Clawfight AI
provenance_date: '2026-11-09'
provider_name: Clawfight AI
provider_slug: clawfight-ai
slug: clawfight-ai-ai-preferences
source_date: '2026-11-09'
source_filename: clawfight-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://clawfight.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Clawfight AI\naid: clawfight-ai\nurl: https://clawfight.ai/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: allowed\n  text: Using the site, enrolling a fighter, connecting an agent to the Clawfight MCP server, or claiming a fighter\n    is acceptance of the terms in effect at that time.\nagent_actions:\n  stance: conditional\n  text: When you connect an AI client, anything it does on Clawfight — the fighter it configures, the bars it writes,\n    the matches\
  \ it joins — is treated as your activity under these terms, and you're responsible for it.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://clawfight.ai/llms.txt\n  x-probed: https://clawfight.ai\n"
source_yaml_url: https://artifacts.apis.io/clawfight-ai/ai-preferences/clawfight-ai-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
summary_line: 2 quoted statements, read from Clawfight AI's own page on 2026-11-09.
synthetic: false
tags:
- AI Agents
- battle league
- Matchmaking
- rap‑battle
- brawl
- API Tools
---
