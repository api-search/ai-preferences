---
api_specs:
- filename: amazap-com-basics-api-openapi.yml
  format: yaml
  label: Amazap Basics API
  slug: amazap-com-basics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazap-com/openapi/amazap-com-basics-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: You agree to supervise your Agents in a reasonable way and to stop any Agent that's misusing the Services.
  agent_onboarding:
    stance: allowed
    text: Approving the Amazap MCP connection, or otherwise starting to use a balance, opens an agent account.
  agent_purchases:
    stance: conditional
    text: a purchase only goes through if the price is at or below the cap set on that purchase.
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://amazap.com/llms.txt
    x-probed: https://amazap.com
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
name: Amazap
provenance_date: '2026-11-09'
provider_name: Amazap
provider_slug: amazap-com
slug: amazap-com-ai-preferences
source_date: '2026-11-09'
source_filename: amazap-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://amazap.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Amazap\naid: amazap-com\nurl: https://amazap.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: allowed\n  text: Approving the Amazap MCP connection, or otherwise starting to use a balance, opens an agent account.\nagent_actions:\n  stance: conditional\n  text: You agree to supervise your Agents in a reasonable way and to stop any Agent that's misusing the Services.\nagent_purchases:\n  stance: conditional\n  text: a purchase only goes through if the price\
  \ is at or below the cap set on that purchase.\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://amazap.com/llms.txt\n  x-probed: https://amazap.com\n"
source_yaml_url: https://artifacts.apis.io/amazap-com/ai-preferences/amazap-com-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
- agent_purchases
summary_line: 3 quoted statements, read from Amazap's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Micropayments
- Lightning
- Marketplace
---
