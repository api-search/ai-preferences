---
api_specs:
- filename: craigmbrown-com-a2a-api-openapi.yml
  format: yaml
  label: Craig Brown (BlindOracle) A2a API
  slug: craigmbrown-com-a2a-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craigmbrown-com/openapi/craigmbrown-com-a2a-api-openapi.yml
- filename: craigmbrown-com-bundle-api-openapi.yml
  format: yaml
  label: Craig Brown (BlindOracle) Bundle API
  slug: craigmbrown-com-bundle-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craigmbrown-com/openapi/craigmbrown-com-bundle-api-openapi.yml
- filename: craigmbrown-com-discovery-api-openapi.yml
  format: yaml
  label: Craig Brown (BlindOracle) Discovery API
  slug: craigmbrown-com-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craigmbrown-com/openapi/craigmbrown-com-discovery-api-openapi.yml
- filename: craigmbrown-com-execution-api-openapi.yml
  format: yaml
  label: Craig Brown (BlindOracle) Execution API
  slug: craigmbrown-com-execution-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craigmbrown-com/openapi/craigmbrown-com-execution-api-openapi.yml
- filename: craigmbrown-com-identity-api-openapi.yml
  format: yaml
  label: Craig Brown (BlindOracle) Identity API
  slug: craigmbrown-com-identity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craigmbrown-com/openapi/craigmbrown-com-identity-api-openapi.yml
- filename: craigmbrown-com-payment-api-openapi.yml
  format: yaml
  label: Craig Brown (BlindOracle) Payment API
  slug: craigmbrown-com-payment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craigmbrown-com/openapi/craigmbrown-com-payment-api-openapi.yml
- filename: craigmbrown-com-provider-api-openapi.yml
  format: yaml
  label: Craig Brown (BlindOracle) Provider API
  slug: craigmbrown-com-provider-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craigmbrown-com/openapi/craigmbrown-com-provider-api-openapi.yml
- filename: craigmbrown-com-utility-api-openapi.yml
  format: yaml
  label: Craig Brown (BlindOracle) Utility API
  slug: craigmbrown-com-utility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craigmbrown-com/openapi/craigmbrown-com-utility-api-openapi.yml
- filename: craigmbrown-com-verify-us-api-openapi.yml
  format: yaml
  label: Craig Brown (BlindOracle) Verify Us API
  slug: craigmbrown-com-verify-us-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craigmbrown-com/openapi/craigmbrown-com-verify-us-api-openapi.yml
- filename: craigmbrown-com-webhooks-asyncapi.json
  format: json
  label: Craig Brown (BlindOracle) Job Webhooks
  slug: craigmbrown-com-job-webhooks
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/craigmbrown-com/asyncapi/craigmbrown-com-webhooks-asyncapi.json
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Trial usage is subject to standard rate limits (100 req/min)
  agent_onboarding:
    stance: allowed
    text: No signup, deposit or API key is required to buy a service; a funded Base wallet is the buyer's identity
  agent_purchases:
    stance: allowed
    text: Paid endpoints use x402 micropayments in USDC on Base L2
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: https://craigmbrown.com/llms.txt
    x-probed: https://craigmbrown.com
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
name: Craig Brown (BlindOracle)
provenance_date: '2026-11-09'
provider_name: Craig Brown (BlindOracle)
provider_slug: craigmbrown-com
slug: craigmbrown-com-ai-preferences
source_date: '2026-11-09'
source_filename: craigmbrown-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://craigmbrown.com/blindoracle/terms.html
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Craig Brown (BlindOracle)\naid: craigmbrown-com\nurl: https://craigmbrown.com/blindoracle/terms.html\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: allowed\n  text: No signup, deposit or API key is required to buy a service; a funded Base wallet is the buyer's identity\nagent_actions:\n  stance: conditional\n  text: Trial usage is subject to standard rate limits (100 req/min)\nagent_purchases:\n  stance: allowed\n  text: Paid endpoints use x402 micropayments in USDC\
  \ on Base L2\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://craigmbrown.com/llms.txt\n  x-probed: https://craigmbrown.com\n"
source_yaml_url: https://artifacts.apis.io/craigmbrown-com/ai-preferences/craigmbrown-com-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
- agent_purchases
summary_line: 3 quoted statements, read from Craig Brown (BlindOracle)'s own page on 2026-11-09.
synthetic: false
tags:
- Company
- AI Agents
- Agent Marketplace
- Security Audits
- x402
- Payments
- Blockchain
- MCP
- A2A
- Trust
---
