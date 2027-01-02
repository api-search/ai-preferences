---
api_specs:
- filename: arkestro-webhooks-api-openapi.yml
  format: yaml
  label: Arkestro Webhooks API
  slug: arkestro-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arkestro/openapi/arkestro-webhooks-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use cheats, exploits, automation software, bots, hacks, mods or any unauthorized software designed to modify or interfere with any Arkestro Properties
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: You hereby consent to Arkestro utilizing the data you submit to the Services for the purposes of delivering and improving the Services and the recommendations made by the Services.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://arkestro.com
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
name: Arkestro
provenance_date: '2026-11-09'
provider_name: Arkestro
provider_slug: arkestro
slug: arkestro-ai-preferences
source_date: '2026-11-09'
source_filename: arkestro-ai-preferences.yml
source_heading: AI Preferences
source_page: https://arkestro.com/terms-of-use/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Arkestro\naid: arkestro\nurl: https://arkestro.com/terms-of-use/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: You hereby consent to Arkestro utilizing the data you submit to the Services for the purposes of delivering\n    and improving the Services and the recommendations made by the Services.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use cheats, exploits, automation software, bots, hacks, mods or any unauthorized software\
  \ designed to modify\n    or interfere with any Arkestro Properties\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://arkestro.com\n"
source_yaml_url: https://artifacts.apis.io/arkestro/ai-preferences/arkestro-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from Arkestro's own page on 2026-11-09.
synthetic: false
tags:
- Procurement
- Sourcing
- Supply Chain
- Spend Management
- E-sourcing
- Supplier Management
- Purchase Orders
- Procurement Analytics
- Enterprise Software
- Predictive Procurement
- MCP
- Webhook
---
