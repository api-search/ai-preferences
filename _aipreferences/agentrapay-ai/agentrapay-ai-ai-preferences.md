---
api_specs:
- filename: agentrapay-ai-agents-api-openapi.yml
  format: yaml
  label: Agentra Agents API
  slug: agentrapay-ai-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentrapay-ai/openapi/agentrapay-ai-agents-api-openapi.yml
- filename: agentrapay-ai-authorizations-api-openapi.yml
  format: yaml
  label: Agentra Authorizations API
  slug: agentrapay-ai-authorizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentrapay-ai/openapi/agentrapay-ai-authorizations-api-openapi.yml
- filename: agentrapay-ai-health-api-openapi.yml
  format: yaml
  label: Agentra Health API
  slug: agentrapay-ai-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentrapay-ai/openapi/agentrapay-ai-health-api-openapi.yml
- filename: agentrapay-ai-trust-api-openapi.yml
  format: yaml
  label: Agentra Trust API
  slug: agentrapay-ai-trust-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentrapay-ai/openapi/agentrapay-ai-trust-api-openapi.yml
- filename: agentrapay-ai-wallets-api-openapi.yml
  format: yaml
  label: Agentra Wallets API
  slug: agentrapay-ai-wallets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentrapay-ai/openapi/agentrapay-ai-wallets-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: unstated
    text: null
  agent_onboarding:
    stance: allowed
    text: To use the Service, you register an agent via the API.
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
    llms_txt_url: https://agentrapay.ai/llms.txt
    x-probed: https://agentrapay.ai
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
name: Agentra
provenance_date: '2026-11-09'
provider_name: Agentra
provider_slug: agentrapay-ai
slug: agentrapay-ai-ai-preferences
source_date: '2026-11-09'
source_filename: agentrapay-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://agentrapay.ai/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Agentra\naid: agentrapay-ai\nurl: https://agentrapay.ai/terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: allowed\n  text: To use the Service, you register an agent via the API.\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://agentrapay.ai/llms.txt\n  x-probed: https://agentrapay.ai\n"
source_yaml_url: https://artifacts.apis.io/agentrapay-ai/ai-preferences/agentrapay-ai-ai-preferences.yml
stated_fields:
- agent_onboarding
summary_line: 1 quoted statement, read from Agentra's own page on 2026-11-09.
synthetic: false
tags:
- Identity Verification
- Reputation Scoring
- Transaction Authorization
- Non-Custodial Wallet
- Agent Infrastructure
---
