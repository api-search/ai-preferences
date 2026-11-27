---
api_specs:
- filename: useagentbank-payouts-api-openapi.yml
  format: yaml
  label: AgentBank Payouts API
  slug: useagentbank-payouts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/useagentbank/openapi/useagentbank-payouts-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Connecting an AI assistant does not by itself authorize every future transaction.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: conditional
    text: Check the recipient, account or wallet address, amount, currency, fees, and funding instructions before authorizing a payment.
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: https://useagentbank.com/llms.txt
    x-probed: https://useagentbank.com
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
name: AgentBank
provenance_date: '2026-11-10'
provider_name: AgentBank
provider_slug: useagentbank
slug: useagentbank-ai-preferences
source_date: '2026-11-10'
source_filename: useagentbank-ai-preferences.yml
source_heading: AI Preferences
source_page: https://useagentbank.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: AgentBank\naid: useagentbank\nurl: https://useagentbank.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Connecting an AI assistant does not by itself authorize every future transaction.\nagent_purchases:\n  stance: conditional\n  text: Check the recipient, account or wallet address, amount, currency, fees, and funding instructions before\n    authorizing a payment.\nsignals:\n  aipref_header:\
  \ false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://useagentbank.com/llms.txt\n  x-probed: https://useagentbank.com\n"
source_yaml_url: https://artifacts.apis.io/useagentbank/ai-preferences/useagentbank-ai-preferences.yml
stated_fields:
- agent_actions
- agent_purchases
summary_line: 2 quoted statements, read from AgentBank's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Finance
- Artificial Intelligence
- Banking
- Cryptocurrency
- Payments
---
