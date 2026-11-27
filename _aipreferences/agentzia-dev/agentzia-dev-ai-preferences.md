---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: When you authorize a coding agent or MCP client, you authorize it to read your credit balance, start analyses, read reports, retry eligible runs, and request checkout links on your behalf.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: prohibited
    text: An agent can request a Stripe checkout URL but cannot provide card details to Agentzia or complete payment through MCP.
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.agentzia.dev/llms.txt
    x-probed: https://agentzia.dev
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
name: Morphologic AI Inc.
provenance_date: '2026-11-09'
provider_name: Morphologic AI Inc.
provider_slug: agentzia-dev
slug: agentzia-dev-ai-preferences
source_date: '2026-11-09'
source_filename: agentzia-dev-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.agentzia.dev/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Morphologic AI Inc.\naid: agentzia-dev\nurl: https://www.agentzia.dev/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: When you authorize a coding agent or MCP client, you authorize it to read your credit balance, start analyses,\n    read reports, retry eligible runs, and request checkout links on your behalf.\nagent_purchases:\n  stance: prohibited\n  text: An agent can request a Stripe\
  \ checkout URL but cannot provide card details to Agentzia or complete payment\n    through MCP.\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.agentzia.dev/llms.txt\n  x-probed: https://agentzia.dev\n"
source_yaml_url: https://artifacts.apis.io/agentzia-dev/ai-preferences/agentzia-dev-ai-preferences.yml
stated_fields:
- agent_actions
- agent_purchases
summary_line: 2 quoted statements, read from Morphologic AI Inc.'s own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Geo
- Product Testing
- Generative AI
- Analytics
- Company
---
