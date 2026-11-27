---
api_specs:
- filename: cc0-company-openapi-generated.yml
  format: yaml
  label: CC0 Company API
  slug: cc0-company-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cc0-company/openapi/_ae-authored/cc0-company-openapi-generated.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: unstated
    text: null
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: conditional
    text: An AI agent ordering a print gives the warranty in 8.2 on behalf of the person it acts for and of its operator
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://cc0.company/llms.txt
    x-probed: https://cc0.company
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
name: CC0 Company
provenance_date: '2026-11-09'
provider_name: CC0 Company
provider_slug: cc0-company
slug: cc0-company-ai-preferences
source_date: '2026-11-09'
source_filename: cc0-company-ai-preferences.yml
source_heading: AI Preferences
source_page: https://app.cc0.company/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: CC0 Company\naid: cc0-company\nurl: https://app.cc0.company/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: conditional\n  text: An AI agent ordering a print gives the warranty in 8.2 on behalf of the person it acts for and of its operator\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://cc0.company/llms.txt\n\
  \  x-probed: https://cc0.company\n"
source_yaml_url: https://artifacts.apis.io/cc0-company/ai-preferences/cc0-company-ai-preferences.yml
stated_fields:
- agent_purchases
summary_line: 1 quoted statement, read from CC0 Company's own page on 2026-11-09.
synthetic: false
tags:
- Digital Art
- Social Network
- NFT
- live auctions
- Token Launch
- AI Agents
---
