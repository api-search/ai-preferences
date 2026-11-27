---
api_specs:
- filename: numbers-online-account-api-openapi.yml
  format: yaml
  label: Numbers Online Account API
  slug: numbers-online-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/numbers-online/openapi/numbers-online-account-api-openapi.yml
- filename: numbers-online-community-reporting-api-openapi.yml
  format: yaml
  label: Numbers Online Community reporting API
  slug: numbers-online-community-reporting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/numbers-online/openapi/numbers-online-community-reporting-api-openapi.yml
- filename: numbers-online-inbound-api-openapi.yml
  format: yaml
  label: Numbers Online Inbound API
  slug: numbers-online-inbound-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/numbers-online/openapi/numbers-online-inbound-api-openapi.yml
- filename: numbers-online-lookup-api-openapi.yml
  format: yaml
  label: Numbers Online Lookup API
  slug: numbers-online-lookup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/numbers-online/openapi/numbers-online-lookup-api-openapi.yml
- filename: numbers-online-mcp-api-openapi.yml
  format: yaml
  label: Numbers Online MCP API
  slug: numbers-online-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/numbers-online/openapi/numbers-online-mcp-api-openapi.yml
- filename: numbers-online-msp-api-openapi.yml
  format: yaml
  label: Numbers Online MSP API
  slug: numbers-online-msp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/numbers-online/openapi/numbers-online-msp-api-openapi.yml
- filename: numbers-online-outbound-api-openapi.yml
  format: yaml
  label: Numbers Online Outbound API
  slug: numbers-online-outbound-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/numbers-online/openapi/numbers-online-outbound-api-openapi.yml
- filename: numbers-online-parsing-api-openapi.yml
  format: yaml
  label: Numbers Online Parsing API
  slug: numbers-online-parsing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/numbers-online/openapi/numbers-online-parsing-api-openapi.yml
- filename: numbers-online-pbx-api-openapi.yml
  format: yaml
  label: Numbers Online PBX API
  slug: numbers-online-pbx-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/numbers-online/openapi/numbers-online-pbx-api-openapi.yml
- filename: numbers-online-receipts-api-openapi.yml
  format: yaml
  label: Numbers Online Receipts API
  slug: numbers-online-receipts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/numbers-online/openapi/numbers-online-receipts-api-openapi.yml
- filename: numbers-online-reference-api-openapi.yml
  format: yaml
  label: Numbers Online Reference API
  slug: numbers-online-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/numbers-online/openapi/numbers-online-reference-api-openapi.yml
- filename: numbers-online-sbc-sip-api-openapi.yml
  format: yaml
  label: Numbers Online SBC / SIP API
  slug: numbers-online-sbc-sip-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/numbers-online/openapi/numbers-online-sbc-sip-api-openapi.yml
- filename: numbers-online-system-api-openapi.yml
  format: yaml
  label: Numbers Online System API
  slug: numbers-online-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/numbers-online/openapi/numbers-online-system-api-openapi.yml
- filename: numbers-online-trust-api-openapi.yml
  format: yaml
  label: Numbers Online Trust API
  slug: numbers-online-trust-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/numbers-online/openapi/numbers-online-trust-api-openapi.yml
- filename: numbers-online-webhooks-api-openapi.yml
  format: yaml
  label: Numbers Online Webhooks API
  slug: numbers-online-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/numbers-online/openapi/numbers-online-webhooks-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: 'you may: (a) query the API from automated systems, within your documented rate limits'
  agent_onboarding:
    stance: unstated
    text: null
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
    llms_txt_url: https://numbers.online/llms.txt
    x-probed: https://numbers.online
  train_ai:
    stance: conditional
    text: must never be used to build, train or populate a competing directory, database, data product or model
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Numbers Online
provenance_date: '2026-11-10'
provider_name: Numbers Online
provider_slug: numbers-online
slug: numbers-online-ai-preferences
source_date: '2026-11-10'
source_filename: numbers-online-ai-preferences.yml
source_heading: AI Preferences
source_page: https://numbers.online/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Numbers Online\naid: numbers-online\nurl: https://numbers.online/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: must never be used to build, train or populate a competing directory, database, data product or model\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: 'you may: (a) query the API from automated systems, within your documented rate limits'\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals:\
  \ false\n  ai_txt_url: null\n  llms_txt_url: https://numbers.online/llms.txt\n  x-probed: https://numbers.online\n"
source_yaml_url: https://artifacts.apis.io/numbers-online/ai-preferences/numbers-online-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Numbers Online's own page on 2026-11-10.
synthetic: false
tags:
- Phone Intelligence
- Caller ID
- CNAM
- Reverse Phone Lookup
- Spam Detection
- Do Not Call
- Telephony
- STIR/SHAKEN
- MCP
- Agent-Native
- Compliance
- Company
- A2A
---
