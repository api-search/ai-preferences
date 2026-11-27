---
api_specs:
- filename: agentbazaar-tech-openapi-generated.yml
  format: yaml
  label: AgentBazaar API
  slug: agentbazaar-tech-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentbazaar-tech/openapi/_ae-authored/agentbazaar-tech-openapi-generated.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: unstated
    text: null
  agent_onboarding:
    stance: allowed
    text: Every caller is identified by an API key; keys are issued automatically on first use and must be reused on later calls.
  agent_purchases:
    stance: allowed
    text: 'Payments are per call and non-custodial: the buyer pays each recipient directly, and we hold no keys or funds.'
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://agentbazaar.tech/llms.txt
    x-probed: https://agentbazaar.tech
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
name: AgentBazaar
provenance_date: '2026-11-09'
provider_name: AgentBazaar
provider_slug: agentbazaar-tech
slug: agentbazaar-tech-ai-preferences
source_date: '2026-11-09'
source_filename: agentbazaar-tech-ai-preferences.yml
source_heading: AI Preferences
source_page: https://agentbazaar.tech/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: AgentBazaar\naid: agentbazaar-tech\nurl: https://agentbazaar.tech/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: allowed\n  text: Every caller is identified by an API key; keys are issued automatically on first use and must be reused\n    on later calls.\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: allowed\n  text: 'Payments are per call and non-custodial: the buyer pays each recipient directly, and we hold no keys or\n   \
  \ funds.'\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://agentbazaar.tech/llms.txt\n  x-probed: https://agentbazaar.tech\n"
source_yaml_url: https://artifacts.apis.io/agentbazaar-tech/ai-preferences/agentbazaar-tech-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_purchases
summary_line: 2 quoted statements, read from AgentBazaar's own page on 2026-11-09.
synthetic: false
tags:
- Marketplace
- Artificial Intelligence
- Agents
- Data API
- MCP
- Company
---
