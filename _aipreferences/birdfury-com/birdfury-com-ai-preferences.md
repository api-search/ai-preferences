---
api_specs:
- filename: birdfury-com-api-openapi.json
  format: json
  label: Birdfury agent API API
  slug: birdfury-agent-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/birdfury-com/openapi/_original/birdfury-com-api-openapi.json
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: If you use Birdfury on behalf of an organisation or run an autonomous agent on it, you accept these terms for that organisation or agent and are responsible for what it does.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: conditional
    text: Some machine-to-machine API calls may be priced over the x402 protocol; the price is quoted before the call runs.
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://birdfury.com/llms.txt
    x-probed: https://birdfury.com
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
name: DeblockX Labs
provenance_date: '2026-11-09'
provider_name: DeblockX Labs
provider_slug: birdfury-com
slug: birdfury-com-ai-preferences
source_date: '2026-11-09'
source_filename: birdfury-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://birdfury.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: DeblockX Labs\naid: birdfury-com\nurl: https://birdfury.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: If you use Birdfury on behalf of an organisation or run an autonomous agent on it, you accept these terms\n    for that organisation or agent and are responsible for what it does.\nagent_purchases:\n  stance: conditional\n  text: Some machine-to-machine API calls may be priced over\
  \ the x402 protocol; the price is quoted before the call\n    runs.\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://birdfury.com/llms.txt\n  x-probed: https://birdfury.com\n"
source_yaml_url: https://artifacts.apis.io/birdfury-com/ai-preferences/birdfury-com-ai-preferences.yml
stated_fields:
- agent_actions
- agent_purchases
summary_line: 2 quoted statements, read from DeblockX Labs's own page on 2026-11-09.
synthetic: false
tags:
- Research Marketplace
- Cryptocurrency
- Token Due Diligence
- Mission Board
- Non-Custodial
- Manual Payments
---
