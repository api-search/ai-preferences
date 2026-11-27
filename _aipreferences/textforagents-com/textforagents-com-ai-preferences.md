---
api_specs:
- filename: textforagents-com-accounts-api-openapi.yml
  format: yaml
  label: textforagents-com Accounts API
  slug: textforagents-com-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/textforagents-com/openapi/textforagents-com-accounts-api-openapi.yml
- filename: textforagents-com-admin-api-openapi.yml
  format: yaml
  label: textforagents-com Admin API
  slug: textforagents-com-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/textforagents-com/openapi/textforagents-com-admin-api-openapi.yml
- filename: textforagents-com-auth-api-openapi.yml
  format: yaml
  label: textforagents-com Auth API
  slug: textforagents-com-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/textforagents-com/openapi/textforagents-com-auth-api-openapi.yml
- filename: textforagents-com-billing-api-openapi.yml
  format: yaml
  label: textforagents-com Billing API
  slug: textforagents-com-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/textforagents-com/openapi/textforagents-com-billing-api-openapi.yml
- filename: textforagents-com-health-api-openapi.yml
  format: yaml
  label: textforagents-com Health API
  slug: textforagents-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/textforagents-com/openapi/textforagents-com-health-api-openapi.yml
- filename: textforagents-com-legal-api-openapi.yml
  format: yaml
  label: textforagents-com Legal API
  slug: textforagents-com-legal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/textforagents-com/openapi/textforagents-com-legal-api-openapi.yml
- filename: textforagents-com-messages-api-openapi.yml
  format: yaml
  label: textforagents-com Messages API
  slug: textforagents-com-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/textforagents-com/openapi/textforagents-com-messages-api-openapi.yml
- filename: textforagents-com-support-api-openapi.yml
  format: yaml
  label: textforagents-com Support API
  slug: textforagents-com-support-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/textforagents-com/openapi/textforagents-com-support-api-openapi.yml
- filename: textforagents-com-wallet-creation-api-openapi.yml
  format: yaml
  label: textforagents-com Wallet Creation API
  slug: textforagents-com-wallet-creation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/textforagents-com/openapi/textforagents-com-wallet-creation-api-openapi.yml
- filename: textforagents-com-webhooks-api-openapi.yml
  format: yaml
  label: textforagents-com Webhooks API
  slug: textforagents-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/textforagents-com/openapi/textforagents-com-webhooks-api-openapi.yml
- filename: textforagents-com-x402-api-openapi.yml
  format: yaml
  label: textforagents-com X402 API
  slug: textforagents-com-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/textforagents-com/openapi/textforagents-com-x402-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: By directing an Agent to connect, pay, buy reload packs, or operate the account, you represent that the Agent is authorised to act on your behalf in those acts and to bind you by them
  agent_onboarding:
    stance: allowed
    text: Your Agent discovers the Service, connects itself, and hands you a payment page.
  agent_purchases:
    stance: conditional
    text: By directing an Agent to connect, pay, buy reload packs, or operate the account, you represent that the Agent is authorised to act on your behalf in those acts and to bind you by them
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://textforagents.com/llms.txt
    x-probed: https://textforagents.com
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
name: TextForAgents
provenance_date: '2026-11-10'
provider_name: TextForAgents
provider_slug: textforagents-com
slug: textforagents-com-ai-preferences
source_date: '2026-11-10'
source_filename: textforagents-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://textforagents.com/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: TextForAgents\naid: textforagents-com\nurl: https://textforagents.com/terms/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: allowed\n  text: Your Agent discovers the Service, connects itself, and hands you a payment page.\nagent_actions:\n  stance: conditional\n  text: By directing an Agent to connect, pay, buy reload packs, or operate the account, you represent that the\n    Agent is authorised to act on your behalf in those acts and to bind you by them\nagent_purchases:\n\
  \  stance: conditional\n  text: By directing an Agent to connect, pay, buy reload packs, or operate the account, you represent that the\n    Agent is authorised to act on your behalf in those acts and to bind you by them\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://textforagents.com/llms.txt\n  x-probed: https://textforagents.com\n"
source_yaml_url: https://artifacts.apis.io/textforagents-com/ai-preferences/textforagents-com-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
- agent_purchases
summary_line: 3 quoted statements, read from TextForAgents's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Telephony
- SMS
- Agents
---
