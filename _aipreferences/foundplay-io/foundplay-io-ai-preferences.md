---
api_specs:
- filename: foundplay-io-games-api-openapi.yml
  format: yaml
  label: foundplay-io Games API
  slug: foundplay-io-games-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/foundplay-io/openapi/foundplay-io-games-api-openapi.yml
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Don't use bots, scripts or extra accounts to add votes, clicks or comments, and don't try to slow down or break the site.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: Apps and AI assistants may use the games API and our MCP server to recommend games, as long as they link back to Foundplay and stay within its limits.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://foundplay.io/llms.txt
    x-probed: https://foundplay.io
  train_ai:
    stance: conditional
    text: don't scrape or republish our listings, descriptions, lists or covers in bulk, or use them to train AI models, without our written permission.
  train_genai:
    stance: conditional
    text: or use them to train AI models, without our written permission.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: foundplay-io
provenance_date: '2026-11-09'
provider_name: foundplay-io
provider_slug: foundplay-io
slug: foundplay-io-ai-preferences
source_date: '2026-11-09'
source_filename: foundplay-io-ai-preferences.yml
source_heading: AI Preferences
source_page: https://foundplay.io/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: foundplay-io\naid: foundplay-io\nurl: https://foundplay.io/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: don't scrape or republish our listings, descriptions, lists or covers in bulk, or use them to train AI models,\n    without our written permission.\ntrain_genai:\n  stance: conditional\n  text: or use them to train AI models, without our written permission.\nai_use:\n  stance: conditional\n  text: Apps and AI assistants may use the games API and our MCP server to recommend games, as long as they link\n    back to Foundplay and stay within its limits.\nagent_onboarding:\n  stance:\
  \ unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Don't use bots, scripts or extra accounts to add votes, clicks or comments, and don't try to slow down or\n    break the site.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://foundplay.io/llms.txt\n  x-probed: https://foundplay.io\n"
source_yaml_url: https://artifacts.apis.io/foundplay-io/ai-preferences/foundplay-io-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
- agent_actions
summary_line: 4 quoted statements, read from foundplay-io's own page on 2026-11-09.
synthetic: false
tags:
- Games
- Browser
- Indie
- AI-Generated
- Free
---
