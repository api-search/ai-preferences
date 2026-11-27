---
api_specs:
- filename: ontraport-metadata-api-openapi.yml
  format: yaml
  label: Ontraport Metadata API
  slug: ontraport-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ontraport/openapi/ontraport-metadata-api-openapi.yml
- filename: ontraport-objects-api-openapi.yml
  format: yaml
  label: Ontraport Objects API
  slug: ontraport-objects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ontraport/openapi/ontraport-objects-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: unstated
    text: null
  agent_onboarding:
    stance: prohibited
    text: Accounts registered by “bots” or other automated methods are not permitted.
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: To provide AI Features, Ontraport processes your Input, Output, and the data in your Account that is relevant to your request
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://ontraport.com
  train_ai:
    stance: prohibited
    text: The service provider will not rent or sell the client's customer database information, and will access or use it only to provide the Service, including AI Features you choose to use, and as described in these Terms.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Ontraport
provenance_date: '2026-11-10'
provider_name: Ontraport
provider_slug: ontraport
slug: ontraport-ai-preferences
source_date: '2026-11-10'
source_filename: ontraport-ai-preferences.yml
source_heading: AI Preferences
source_page: https://ontraport.com/legal
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Ontraport\naid: ontraport\nurl: https://ontraport.com/legal\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: prohibited\n  text: The service provider will not rent or sell the client's customer database information, and will access or\n    use it only to provide the Service, including AI Features you choose to use, and as described in these Terms.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: To provide AI Features, Ontraport processes your Input, Output, and the data in your Account that is relevant\n    to your request\nagent_onboarding:\n  stance:\
  \ prohibited\n  text: Accounts registered by “bots” or other automated methods are not permitted.\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://ontraport.com\n"
source_yaml_url: https://artifacts.apis.io/ontraport/ai-preferences/ontraport-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_onboarding
summary_line: 3 quoted statements, read from Ontraport's own page on 2026-11-10.
synthetic: false
tags:
- CRM
- Marketing Automation
- Email Marketing
- E-Commerce
- Landing Pages
- Membership Sites
- MCP
- AI Agents
- Payments
- Sales Automation
---
