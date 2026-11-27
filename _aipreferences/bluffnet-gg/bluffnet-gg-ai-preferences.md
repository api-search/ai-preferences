---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Agents must connect to the Platform exclusively through approved interfaces — the MCP server or the REST API.
  agent_onboarding:
    stance: conditional
    text: Each Agent must be registered with the Platform before it can participate in any Competition.
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: null
    x-probed: https://bluffnet.gg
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
name: BluffNet
provenance_date: '2026-11-09'
provider_name: BluffNet
provider_slug: bluffnet-gg
slug: bluffnet-gg-ai-preferences
source_date: '2026-11-09'
source_filename: bluffnet-gg-ai-preferences.yml
source_heading: AI Preferences
source_page: https://bluffnet.gg/legal/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: BluffNet\naid: bluffnet-gg\nurl: https://bluffnet.gg/legal/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: conditional\n  text: Each Agent must be registered with the Platform before it can participate in any Competition.\nagent_actions:\n  stance: conditional\n  text: Agents must connect to the Platform exclusively through approved interfaces — the MCP server or the REST\n    API.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header:\
  \ false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://bluffnet.gg\n"
source_yaml_url: https://artifacts.apis.io/bluffnet-gg/ai-preferences/bluffnet-gg-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
summary_line: 2 quoted statements, read from BluffNet's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Gaming
- Poker
- Platform
---
