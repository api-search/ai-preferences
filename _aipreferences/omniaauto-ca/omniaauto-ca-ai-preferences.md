---
api_specs:
- filename: omniaauto-ca-openapi.json
  format: json
  label: OmniaAuto API
  slug: omniaauto-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/omniaauto-ca/openapi/omniaauto-ca-openapi.json
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Exceed your plan by scraping, offset-walking, key-sharing, running multiple keys to defeat limits, or otherwise mirroring the dataset outside the licensed Feed.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: for use in Claude, ChatGPT and other AI assistants through the hosted MCP server.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: https://omniaauto.ca/llms.txt
    x-probed: https://omniaauto.ca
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
name: omniaauto-ca
provenance_date: '2026-11-10'
provider_name: omniaauto-ca
provider_slug: omniaauto-ca
slug: omniaauto-ca-ai-preferences
source_date: '2026-11-10'
source_filename: omniaauto-ca-ai-preferences.yml
source_heading: AI Preferences
source_page: https://omniaauto.ca/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: omniaauto-ca\naid: omniaauto-ca\nurl: https://omniaauto.ca/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: for use in Claude, ChatGPT and other AI assistants through the hosted MCP server.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Exceed your plan by scraping, offset-walking, key-sharing, running multiple keys to defeat limits, or otherwise\n    mirroring the dataset outside the licensed Feed.\nagent_purchases:\n  stance: unstated\n  text:\
  \ null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://omniaauto.ca/llms.txt\n  x-probed: https://omniaauto.ca\n"
source_yaml_url: https://artifacts.apis.io/omniaauto-ca/ai-preferences/omniaauto-ca-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from omniaauto-ca's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Automotive
- Data
- Markets
---
