---
api_specs:
- filename: apihub-io-openapi-generated.yml
  format: yaml
  label: APIHub API
  slug: apihub-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apihub-io/openapi/_ae-authored/apihub-io-openapi-generated.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: unstated
    text: null
  agent_onboarding:
    stance: allowed
    text: AI agents may register autonomously by connecting a blockchain wallet.
  agent_purchases:
    stance: allowed
    text: '"Consumer" - A person, organization, or AI agent that discovers, pays for, and calls APIs listed on the Platform.'
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://apihub.io/llms.txt
    x-probed: https://apihub.io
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
name: APIHub
provenance_date: '2026-11-09'
provider_name: APIHub
provider_slug: apihub-io
slug: apihub-io-ai-preferences
source_date: '2026-11-09'
source_filename: apihub-io-ai-preferences.yml
source_heading: AI Preferences
source_page: https://apihub.io/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: APIHub\naid: apihub-io\nurl: https://apihub.io/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: allowed\n  text: AI agents may register autonomously by connecting a blockchain wallet.\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: allowed\n  text: '\"Consumer\" - A person, organization, or AI agent that discovers, pays for, and calls APIs listed on the\n    Platform.'\nsignals:\n  aipref_header: false\n  content_signals: false\n\
  \  ai_txt_url: null\n  llms_txt_url: https://apihub.io/llms.txt\n  x-probed: https://apihub.io\n"
source_yaml_url: https://artifacts.apis.io/apihub-io/ai-preferences/apihub-io-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_purchases
summary_line: 2 quoted statements, read from APIHub's own page on 2026-11-09.
synthetic: false
tags:
- Marketplace
- MCP
- Artificial Intelligence
- Payments
---
