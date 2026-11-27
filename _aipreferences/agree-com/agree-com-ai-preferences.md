---
api_specs:
- filename: agree-com-agreements-api-openapi.yml
  format: yaml
  label: Agree.com Agreements API
  slug: agree-com-agreements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agree-com/openapi/agree-com-agreements-api-openapi.yml
- filename: agree-com-contacts-api-openapi.yml
  format: yaml
  label: Agree.com Contacts API
  slug: agree-com-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agree-com/openapi/agree-com-contacts-api-openapi.yml
- filename: agree-com-customers-api-openapi.yml
  format: yaml
  label: Agree.com Customers API
  slug: agree-com-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agree-com/openapi/agree-com-customers-api-openapi.yml
- filename: agree-com-invoices-api-openapi.yml
  format: yaml
  label: Agree.com Invoices API
  slug: agree-com-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agree-com/openapi/agree-com-invoices-api-openapi.yml
- filename: agree-com-reports-api-openapi.yml
  format: yaml
  label: Agree.com Reports API
  slug: agree-com-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agree-com/openapi/agree-com-reports-api-openapi.yml
- filename: agree-com-webhooks-api-openapi.yml
  format: yaml
  label: Agree.com Webhooks API
  slug: agree-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agree-com/openapi/agree-com-webhooks-api-openapi.yml
- filename: agree-com-subscriptions-api-openapi.yml
  format: yaml
  label: Agree.com Subscriptions API
  slug: agree-com-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agree-com/openapi/agree-com-subscriptions-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: you will not access the Services through automated or non-human means, whether through a bot, script or otherwise;
  agent_onboarding:
    stance: prohibited
    text: creating user accounts by automated means or under false pretenses.
  agent_purchases:
    stance: prohibited
    text: Use a buying agent or purchasing agent to make purchases on the Services.
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: https://agree.com/ai.txt
    aipref_header: false
    content_signals: false
    llms_txt_url: https://agree.com/llms.txt
    x-probed: https://agree.com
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
name: Agree.com
provenance_date: '2026-11-09'
provider_name: Agree.com
provider_slug: agree-com
slug: agree-com-ai-preferences
source_date: '2026-11-09'
source_filename: agree-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://agree.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Agree.com\naid: agree-com\nurl: https://agree.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: creating user accounts by automated means or under false pretenses.\nagent_actions:\n  stance: prohibited\n  text: you will not access the Services through automated or non-human means, whether through a bot, script or\n    otherwise;\nagent_purchases:\n  stance: prohibited\n  text: Use a buying agent or purchasing agent to make purchases on\
  \ the Services.\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: https://agree.com/ai.txt\n  llms_txt_url: https://agree.com/llms.txt\n  x-probed: https://agree.com\n"
source_yaml_url: https://artifacts.apis.io/agree-com/ai-preferences/agree-com-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
- agent_purchases
summary_line: 3 quoted statements, read from Agree.com's own page on 2026-11-09.
synthetic: false
tags:
- Agreements
- E-Signature
- Contract Management
- Invoicing
- Billing
- Payments
- Accounts Receivable
- Fintech
- Financial Services
- Webhook
- MCP
- Agent-Native
---
