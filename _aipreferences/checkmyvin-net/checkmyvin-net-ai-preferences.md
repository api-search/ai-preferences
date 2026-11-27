---
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Other automated access should identify itself with a User-Agent.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: prohibited
    text: Scrape or automate purchases, or share credits across an organisation as a substitute for volume licensing we do not offer.
  ai_use:
    stance: allowed
    text: The Model Context Protocol server at /api/mcp is provided for AI assistants (Claude Desktop, Claude.ai, ChatGPT custom connectors) to retrieve VIN data on behalf of human users.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://checkmyvin.net/llms.txt
    x-probed: https://checkmyvin.net
  train_ai:
    stance: conditional
    text: use paid briefings or CheckMyVIN's editorial content to train, fine-tune, benchmark or distil an AI or machine-learning model that competes with CheckMyVIN
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: CheckMyVIN
provenance_date: '2026-11-09'
provider_name: CheckMyVIN
provider_slug: checkmyvin-net
slug: checkmyvin-net-ai-preferences
source_date: '2026-11-09'
source_filename: checkmyvin-net-ai-preferences.yml
source_heading: AI Preferences
source_page: https://checkmyvin.net/legal/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: CheckMyVIN\naid: checkmyvin-net\nurl: https://checkmyvin.net/legal/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: use paid briefings or CheckMyVIN's editorial content to train, fine-tune, benchmark or distil an AI or machine-learning\n    model that competes with CheckMyVIN\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: The Model Context Protocol server at /api/mcp is provided for AI assistants (Claude Desktop, Claude.ai,\n    ChatGPT custom connectors) to retrieve VIN data on behalf of human users.\nagent_onboarding:\n  stance: unstated\n\
  \  text: null\nagent_actions:\n  stance: conditional\n  text: Other automated access should identify itself with a User-Agent.\nagent_purchases:\n  stance: prohibited\n  text: Scrape or automate purchases, or share credits across an organisation as a substitute for volume licensing\n    we do not offer.\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://checkmyvin.net/llms.txt\n  x-probed: https://checkmyvin.net\n"
source_yaml_url: https://artifacts.apis.io/checkmyvin-net/ai-preferences/checkmyvin-net-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
- agent_purchases
summary_line: 4 quoted statements, read from CheckMyVIN's own page on 2026-11-09.
synthetic: false
tags:
- Company
- VIN
- Automotive
- NHTSA
- Free
---
