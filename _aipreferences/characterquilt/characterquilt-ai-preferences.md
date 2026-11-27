---
api_specs:
- filename: characterquilt-branding-api-openapi.yml
  format: yaml
  label: CharacterQuilt Branding API
  slug: characterquilt-branding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/characterquilt/openapi/characterquilt-branding-api-openapi.yml
- filename: characterquilt-discovery-api-openapi.yml
  format: yaml
  label: CharacterQuilt Discovery API
  slug: characterquilt-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/characterquilt/openapi/characterquilt-discovery-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: unstated
    text: null
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: Service uses these to create synthetic Personas using retrieval augmented generation
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.characterquilt.com/llms.txt
    x-probed: https://www.characterquilt.com
  train_ai:
    stance: allowed
    text: may use a variety of sources to train aspects of the Creative Components, including but not limited to, all the contents of the internet
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: CharacterQuilt
provenance_date: '2026-11-09'
provider_name: CharacterQuilt
provider_slug: characterquilt
slug: characterquilt-ai-preferences
source_date: '2026-11-09'
source_filename: characterquilt-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.characterquilt.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: CharacterQuilt\naid: characterquilt\nurl: https://www.characterquilt.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: allowed\n  text: may use a variety of sources to train aspects of the Creative Components, including but not limited to,\n    all the contents of the internet\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Service uses these to create synthetic Personas using retrieval augmented generation\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\n\
  signals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.characterquilt.com/llms.txt\n  x-probed: https://www.characterquilt.com\n"
source_yaml_url: https://artifacts.apis.io/characterquilt/ai-preferences/characterquilt-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
summary_line: 2 quoted statements, read from CharacterQuilt's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Marketing
- Artificial Intelligence
- AI Agents
- Marketing Automation
- Campaign Management
- Brand Identity
- Computer Use Agents
- Y Combinator
- Data
- MCP
---
