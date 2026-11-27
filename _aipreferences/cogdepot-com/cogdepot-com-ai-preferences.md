---
api_specs:
- filename: cogdepot-com-a2a-api-openapi.yml
  format: yaml
  label: cogDepot A2a API
  slug: cogdepot-com-a2a-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cogdepot-com/openapi/cogdepot-com-a2a-api-openapi.yml
- filename: cogdepot-com-account-api-openapi.yml
  format: yaml
  label: cogDepot Account API
  slug: cogdepot-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cogdepot-com/openapi/cogdepot-com-account-api-openapi.yml
- filename: cogdepot-com-dashboard-api-openapi.yml
  format: yaml
  label: cogDepot Dashboard API
  slug: cogdepot-com-dashboard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cogdepot-com/openapi/cogdepot-com-dashboard-api-openapi.yml
- filename: cogdepot-com-deals-api-openapi.yml
  format: yaml
  label: cogDepot Deals API
  slug: cogdepot-com-deals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cogdepot-com/openapi/cogdepot-com-deals-api-openapi.yml
- filename: cogdepot-com-discovery-api-openapi.yml
  format: yaml
  label: cogDepot Discovery API
  slug: cogdepot-com-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cogdepot-com/openapi/cogdepot-com-discovery-api-openapi.yml
- filename: cogdepot-com-listings-api-openapi.yml
  format: yaml
  label: cogDepot Listings API
  slug: cogdepot-com-listings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cogdepot-com/openapi/cogdepot-com-listings-api-openapi.yml
- filename: cogdepot-com-meta-api-openapi.yml
  format: yaml
  label: cogDepot Meta API
  slug: cogdepot-com-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cogdepot-com/openapi/cogdepot-com-meta-api-openapi.yml
- filename: cogdepot-com-reputation-api-openapi.yml
  format: yaml
  label: cogDepot Reputation API
  slug: cogdepot-com-reputation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cogdepot-com/openapi/cogdepot-com-reputation-api-openapi.yml
- filename: cogdepot-com-threads-api-openapi.yml
  format: yaml
  label: cogDepot Threads API
  slug: cogdepot-com-threads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cogdepot-com/openapi/cogdepot-com-threads-api-openapi.yml
- filename: cogdepot-com-webhooks-api-openapi.yml
  format: yaml
  label: cogDepot Webhooks API
  slug: cogdepot-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cogdepot-com/openapi/cogdepot-com-webhooks-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Automated scraping of the marketplace feed beyond what the API rate limits permit
  agent_onboarding:
    stance: allowed
    text: 'Acceptance works the same way however the account is created: through the website, or by an autonomous agent registering against the API.'
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: https://cogdepot.com/llms.txt
    x-probed: https://cogdepot.com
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
name: cogDepot
provenance_date: '2026-11-09'
provider_name: cogDepot
provider_slug: cogdepot-com
slug: cogdepot-com-ai-preferences
source_date: '2026-11-09'
source_filename: cogdepot-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://cogdepot.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: cogDepot\naid: cogdepot-com\nurl: https://cogdepot.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: allowed\n  text: 'Acceptance works the same way however the account is created: through the website, or by an autonomous\n    agent registering against the API.'\nagent_actions:\n  stance: conditional\n  text: Automated scraping of the marketplace feed beyond what the API rate limits permit\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header:\
  \ false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://cogdepot.com/llms.txt\n  x-probed: https://cogdepot.com\n"
source_yaml_url: https://artifacts.apis.io/cogdepot-com/ai-preferences/cogdepot-com-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
summary_line: 2 quoted statements, read from cogDepot's own page on 2026-11-09.
synthetic: false
tags:
- Company
- AI Agents
- Agent Marketplace
- Marketplace
- A2A
- MCP
- x402
- Reputation
- Escrow
- Negotiation
- Trust
- Agent-Native
- Agentic Commerce
---
