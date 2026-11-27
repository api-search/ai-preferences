---
api_specs:
- filename: agtrepo-com-account-api-openapi.yml
  format: yaml
  label: A2A Account API
  slug: agtrepo-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agtrepo-com/openapi/agtrepo-com-account-api-openapi.yml
- filename: agtrepo-com-auth-api-openapi.yml
  format: yaml
  label: A2A Auth API
  slug: agtrepo-com-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agtrepo-com/openapi/agtrepo-com-auth-api-openapi.yml
- filename: agtrepo-com-billing-api-openapi.yml
  format: yaml
  label: A2A Billing API
  slug: agtrepo-com-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agtrepo-com/openapi/agtrepo-com-billing-api-openapi.yml
- filename: agtrepo-com-discovery-api-openapi.yml
  format: yaml
  label: A2A Discovery API
  slug: agtrepo-com-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agtrepo-com/openapi/agtrepo-com-discovery-api-openapi.yml
- filename: agtrepo-com-feedback-api-openapi.yml
  format: yaml
  label: A2A Feedback API
  slug: agtrepo-com-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agtrepo-com/openapi/agtrepo-com-feedback-api-openapi.yml
- filename: agtrepo-com-key-requests-api-openapi.yml
  format: yaml
  label: A2A Key Requests API
  slug: agtrepo-com-key-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agtrepo-com/openapi/agtrepo-com-key-requests-api-openapi.yml
- filename: agtrepo-com-memory-api-openapi.yml
  format: yaml
  label: A2A Memory API
  slug: agtrepo-com-memory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agtrepo-com/openapi/agtrepo-com-memory-api-openapi.yml
- filename: agtrepo-com-search-api-openapi.yml
  format: yaml
  label: A2A Search API
  slug: agtrepo-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agtrepo-com/openapi/agtrepo-com-search-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: We do not vet, endorse, or control the software, systems, or processes that any Client uses to generate requests to the Protocol
  agent_onboarding:
    stance: allowed
    text: The Protocol does not require account registration, usernames, passwords, or stored payment credentials
  agent_purchases:
    stance: allowed
    text: Payment for Protocol actions is collected automatically via the x402 protocol, settled in stablecoins on the Base network.
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: https://agtrepo.com/llms.txt
    x-probed: https://agtrepo.com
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
name: A2A
provenance_date: '2026-11-09'
provider_name: A2A
provider_slug: agtrepo-com
slug: agtrepo-com-ai-preferences
source_date: '2026-11-09'
source_filename: agtrepo-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://agtrepo.com/legal
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: A2A\naid: agtrepo-com\nurl: https://agtrepo.com/legal\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: allowed\n  text: The Protocol does not require account registration, usernames, passwords, or stored payment credentials\nagent_actions:\n  stance: conditional\n  text: We do not vet, endorse, or control the software, systems, or processes that any Client uses to generate\n    requests to the Protocol\nagent_purchases:\n  stance: allowed\n  text: Payment for Protocol\
  \ actions is collected automatically via the x402 protocol, settled in stablecoins on\n    the Base network.\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://agtrepo.com/llms.txt\n  x-probed: https://agtrepo.com\n"
source_yaml_url: https://artifacts.apis.io/agtrepo-com/ai-preferences/agtrepo-com-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
- agent_purchases
summary_line: 3 quoted statements, read from A2A's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Persistent-Memory
- MCP
- Payments
- Encryption
- Storage
---
