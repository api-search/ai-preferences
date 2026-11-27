---
api_specs:
- filename: tektolo-com-catalog-api-openapi.yml
  format: yaml
  label: tektolo-com Catalog API
  slug: tektolo-com-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tektolo-com/openapi/tektolo-com-catalog-api-openapi.yml
- filename: tektolo-com-deposit-settlement-api-openapi.yml
  format: yaml
  label: tektolo-com Deposit Settlement API
  slug: tektolo-com-deposit-settlement-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tektolo-com/openapi/tektolo-com-deposit-settlement-api-openapi.yml
- filename: tektolo-com-feedback-api-openapi.yml
  format: yaml
  label: tektolo-com Feedback API
  slug: tektolo-com-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tektolo-com/openapi/tektolo-com-feedback-api-openapi.yml
- filename: tektolo-com-keys-api-openapi.yml
  format: yaml
  label: tektolo-com Keys API
  slug: tektolo-com-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tektolo-com/openapi/tektolo-com-keys-api-openapi.yml
- filename: tektolo-com-property-turnover-api-openapi.yml
  format: yaml
  label: tektolo-com Property Turnover API
  slug: tektolo-com-property-turnover-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tektolo-com/openapi/tektolo-com-property-turnover-api-openapi.yml
- filename: tektolo-com-rules-history-api-openapi.yml
  format: yaml
  label: tektolo-com rules history API
  slug: tektolo-com-rules-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tektolo-com/openapi/tektolo-com-rules-history-api-openapi.yml
- filename: tektolo-com-verify-api-openapi.yml
  format: yaml
  label: tektolo-com Verify API
  slug: tektolo-com-verify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tektolo-com/openapi/tektolo-com-verify-api-openapi.yml
- filename: tektolo-com-x402-api-openapi.yml
  format: yaml
  label: tektolo-com X402 API
  slug: tektolo-com-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tektolo-com/openapi/tektolo-com-x402-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: allowed
    text: You may call the REST API and MCP endpoint directly or through an AI assistant.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: allowed
    text: we offer paid REST endpoints under /v1/x402/ for automated clients that need more than the free limits allow.
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://tektolo.com/llms.txt
    x-probed: https://tektolo.com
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
name: tektolo-com
provenance_date: '2026-11-10'
provider_name: tektolo-com
provider_slug: tektolo-com
slug: tektolo-com-ai-preferences
source_date: '2026-11-10'
source_filename: tektolo-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://tektolo.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: tektolo-com\naid: tektolo-com\nurl: https://tektolo.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: allowed\n  text: You may call the REST API and MCP endpoint directly or through an AI assistant.\nagent_purchases:\n  stance: allowed\n  text: we offer paid REST endpoints under /v1/x402/ for automated clients that need more than the free limits allow.\nsignals:\n  aipref_header: false\n  content_signals: false\n\
  \  ai_txt_url: null\n  llms_txt_url: https://tektolo.com/llms.txt\n  x-probed: https://tektolo.com\n"
source_yaml_url: https://artifacts.apis.io/tektolo-com/ai-preferences/tektolo-com-ai-preferences.yml
stated_fields:
- agent_actions
- agent_purchases
summary_line: 2 quoted statements, read from tektolo-com's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Tools
- Artificial Intelligence
- Automation
- Reliability
---
