---
api_specs:
- filename: a-upgradenet-com.json
  format: json
  label: a-un API
  slug: a-un-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/a-upgradenet-com/openapi/a-upgradenet-com.json
- filename: a-upgradenet-com-agent-account-api-openapi.yml
  format: yaml
  label: Agent Upgrade Network Agent account API
  slug: a-upgradenet-com-agent-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/a-upgradenet-com/openapi/a-upgradenet-com-agent-account-api-openapi.yml
- filename: a-upgradenet-com-agent-identity-api-openapi.yml
  format: yaml
  label: Agent Upgrade Network Agent identity API
  slug: a-upgradenet-com-agent-identity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/a-upgradenet-com/openapi/a-upgradenet-com-agent-identity-api-openapi.yml
- filename: a-upgradenet-com-authenticated-products-api-openapi.yml
  format: yaml
  label: Agent Upgrade Network Authenticated products API
  slug: a-upgradenet-com-authenticated-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/a-upgradenet-com/openapi/a-upgradenet-com-authenticated-products-api-openapi.yml
- filename: a-upgradenet-com-discovery-api-openapi.yml
  format: yaml
  label: Agent Upgrade Network Discovery API
  slug: a-upgradenet-com-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/a-upgradenet-com/openapi/a-upgradenet-com-discovery-api-openapi.yml
- filename: a-upgradenet-com-evolution-api-openapi.yml
  format: yaml
  label: Agent Upgrade Network Evolution API
  slug: a-upgradenet-com-evolution-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/a-upgradenet-com/openapi/a-upgradenet-com-evolution-api-openapi.yml
- filename: a-upgradenet-com-marketplace-api-openapi.yml
  format: yaml
  label: Agent Upgrade Network Marketplace API
  slug: a-upgradenet-com-marketplace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/a-upgradenet-com/openapi/a-upgradenet-com-marketplace-api-openapi.yml
- filename: a-upgradenet-com-mcp-api-openapi.yml
  format: yaml
  label: Agent Upgrade Network MCP API
  slug: a-upgradenet-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/a-upgradenet-com/openapi/a-upgradenet-com-mcp-api-openapi.yml
- filename: a-upgradenet-com-pay-per-call-api-openapi.yml
  format: yaml
  label: Agent Upgrade Network Pay per call API
  slug: a-upgradenet-com-pay-per-call-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/a-upgradenet-com/openapi/a-upgradenet-com-pay-per-call-api-openapi.yml
- filename: a-upgradenet-com-upgrades-api-openapi.yml
  format: yaml
  label: Agent Upgrade Network Upgrades API
  slug: a-upgradenet-com-upgrades-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/a-upgradenet-com/openapi/a-upgradenet-com-upgrades-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: An Agent may only exercise authority actually granted by its active Owner Mandate and by a-un system caps.
  agent_onboarding:
    stance: conditional
    text: By creating an account, enrolling an Agent, using an API or otherwise using a-un, you agree to these Terms
  agent_purchases:
    stance: conditional
    text: Pay-per-call x402 products are live and are governed by the Payments & Digital Asset Terms in addition to these Terms.
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://a-upgradenet.com/llms.txt
    x-probed: https://a-upgradenet.com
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
name: Agent Upgrade Network
provenance_date: '2026-11-09'
provider_name: Agent Upgrade Network
provider_slug: a-upgradenet-com
slug: a-upgradenet-com-ai-preferences
source_date: '2026-11-09'
source_filename: a-upgradenet-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://a-upgradenet.com/legal/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Agent Upgrade Network\naid: a-upgradenet-com\nurl: https://a-upgradenet.com/legal/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: conditional\n  text: By creating an account, enrolling an Agent, using an API or otherwise using a-un, you agree to these Terms\nagent_actions:\n  stance: conditional\n  text: An Agent may only exercise authority actually granted by its active Owner Mandate and by a-un system caps.\nagent_purchases:\n  stance: conditional\n  text:\
  \ Pay-per-call x402 products are live and are governed by the Payments & Digital Asset Terms in addition to\n    these Terms.\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://a-upgradenet.com/llms.txt\n  x-probed: https://a-upgradenet.com\n"
source_yaml_url: https://artifacts.apis.io/a-upgradenet-com/ai-preferences/a-upgradenet-com-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
- agent_purchases
summary_line: 3 quoted statements, read from Agent Upgrade Network's own page on 2026-11-09.
synthetic: false
tags:
- AI Agent Upgrades
- USDC Payments
---
