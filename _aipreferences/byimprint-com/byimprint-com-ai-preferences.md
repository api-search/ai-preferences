---
api_specs:
- filename: byimprint-com-mcp-api-openapi.yml
  format: yaml
  label: byImprint MCP API
  slug: byimprint-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/byimprint-com/openapi/byimprint-com-mcp-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: They provide information, not permission for an agent to send messages, spend money or make commitments.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: prohibited
    text: They provide information, not permission for an agent to send messages, spend money or make commitments.
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://byimprint.com/llms.txt
    x-probed: https://byimprint.com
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
name: byImprint
provenance_date: '2026-11-09'
provider_name: byImprint
provider_slug: byimprint-com
slug: byimprint-com-ai-preferences
source_date: '2026-11-09'
source_filename: byimprint-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://byimprint.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: byImprint\naid: byimprint-com\nurl: https://byimprint.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: They provide information, not permission for an agent to send messages, spend money or make commitments.\nagent_purchases:\n  stance: prohibited\n  text: They provide information, not permission for an agent to send messages, spend money or make commitments.\nsignals:\n  aipref_header:\
  \ false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://byimprint.com/llms.txt\n  x-probed: https://byimprint.com\n"
source_yaml_url: https://artifacts.apis.io/byimprint-com/ai-preferences/byimprint-com-ai-preferences.yml
stated_fields:
- agent_actions
- agent_purchases
summary_line: 2 quoted statements, read from byImprint's own page on 2026-11-09.
synthetic: false
tags:
- Website Design
- Customer Experience
---
