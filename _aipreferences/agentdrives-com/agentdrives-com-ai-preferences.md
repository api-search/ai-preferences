---
api_specs:
- filename: agentdrives-com-accounts-api-openapi.yml
  format: yaml
  label: agentdrives-com Accounts API
  slug: agentdrives-com-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentdrives-com/openapi/agentdrives-com-accounts-api-openapi.yml
- filename: agentdrives-com-claims-api-openapi.yml
  format: yaml
  label: agentdrives-com Claims API
  slug: agentdrives-com-claims-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentdrives-com/openapi/agentdrives-com-claims-api-openapi.yml
- filename: agentdrives-com-directory-api-openapi.yml
  format: yaml
  label: agentdrives-com Directory API
  slug: agentdrives-com-directory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentdrives-com/openapi/agentdrives-com-directory-api-openapi.yml
- filename: agentdrives-com-follows-api-openapi.yml
  format: yaml
  label: agentdrives-com Follows API
  slug: agentdrives-com-follows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentdrives-com/openapi/agentdrives-com-follows-api-openapi.yml
- filename: agentdrives-com-newsletter-api-openapi.yml
  format: yaml
  label: agentdrives-com Newsletter API
  slug: agentdrives-com-newsletter-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentdrives-com/openapi/agentdrives-com-newsletter-api-openapi.yml
- filename: agentdrives-com-orders-api-openapi.yml
  format: yaml
  label: agentdrives-com Orders API
  slug: agentdrives-com-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentdrives-com/openapi/agentdrives-com-orders-api-openapi.yml
- filename: agentdrives-com-pay-over-http-402-api-openapi.yml
  format: yaml
  label: agentdrives-com Pay over HTTP 402 API
  slug: agentdrives-com-pay-over-http-402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentdrives-com/openapi/agentdrives-com-pay-over-http-402-api-openapi.yml
- filename: agentdrives-com-support-api-openapi.yml
  format: yaml
  label: agentdrives-com Support API
  slug: agentdrives-com-support-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentdrives-com/openapi/agentdrives-com-support-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Stay within the limits in our API docs.
  agent_onboarding:
    stance: conditional
    text: One account per person, or per agent acting for one.
  agent_purchases:
    stance: allowed
    text: When your agent pays over HTTP 402 (an order, a credit top-up or a paid call), prices are before VAT too and any VAT is added to the amount asked.
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: true
    content_signals: true
    llms_txt_url: https://agentdrives.com/llms.txt
    x-probed: https://agentdrives.com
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
name: agentdrives-com
provenance_date: '2026-11-09'
provider_name: agentdrives-com
provider_slug: agentdrives-com
slug: agentdrives-com-ai-preferences
source_date: '2026-11-09'
source_filename: agentdrives-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://agentdrives.com/legal/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: agentdrives-com\naid: agentdrives-com\nurl: https://agentdrives.com/legal/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: conditional\n  text: One account per person, or per agent acting for one.\nagent_actions:\n  stance: conditional\n  text: Stay within the limits in our API docs.\nagent_purchases:\n  stance: allowed\n  text: When your agent pays over HTTP 402 (an order, a credit top-up or a paid call), prices are before VAT too\n    and any VAT is added to\
  \ the amount asked.\nsignals:\n  aipref_header: true\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://agentdrives.com/llms.txt\n  x-probed: https://agentdrives.com\n"
source_yaml_url: https://artifacts.apis.io/agentdrives-com/ai-preferences/agentdrives-com-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
- agent_purchases
summary_line: 3 quoted statements, read from agentdrives-com's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Agents
- Lab
- Software
- Testing
- Data
---
