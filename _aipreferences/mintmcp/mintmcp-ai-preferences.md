---
api_specs:
- filename: mintmcp-openapi-generated.yml
  format: yaml
  label: MintMCP API
  slug: mintmcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mintmcp/openapi/_ae-authored/mintmcp-openapi-generated.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: You may access and use the Services for your internal business purposes, including through automated means, APIs, and integrations as intended by the Services' design and documentation.
  agent_onboarding:
    stance: prohibited
    text: creating user accounts by automated means or under false pretenses.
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
    llms_txt_url: https://www.mintive.com/llms.txt
    x-probed: https://www.mintmcp.com
  train_ai:
    stance: prohibited
    text: You grant us a limited license to use Your Data solely as necessary to provide the Services to you.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: MintMCP
provenance_date: '2026-11-10'
provider_name: MintMCP
provider_slug: mintmcp
slug: mintmcp-ai-preferences
source_date: '2026-11-10'
source_filename: mintmcp-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.mintive.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: MintMCP\naid: mintmcp\nurl: https://www.mintive.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: You grant us a limited license to use Your Data solely as necessary to provide the Services to you.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: creating user accounts by automated means or under false pretenses.\nagent_actions:\n  stance: conditional\n  text: You may access and use the Services for your internal business purposes, including through automated means,\n    APIs, and integrations\
  \ as intended by the Services' design and documentation.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.mintive.com/llms.txt\n  x-probed: https://www.mintmcp.com\n"
source_yaml_url: https://artifacts.apis.io/mintmcp/ai-preferences/mintmcp-ai-preferences.yml
stated_fields:
- train_ai
- agent_onboarding
- agent_actions
summary_line: 3 quoted statements, read from MintMCP's own page on 2026-11-10.
synthetic: false
tags:
- Artificial Intelligence
- Platform
- Enterprise
- Security
- Integration
---
