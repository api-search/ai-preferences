---
api_specs:
- filename: sendoso-marketplace-api-openapi.yml
  format: yaml
  label: Sendoso Marketplace and SmartSend API
  slug: sendoso-marketplace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendoso/openapi/sendoso-marketplace-api-openapi.yml
- filename: sendoso-webhooks-asyncapi.yml
  format: yaml
  label: Sendoso Webhooks
  slug: sendoso-webhooks
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/sendoso/asyncapi/sendoso-webhooks-asyncapi.yml
- filename: sendoso-campaigns-api-openapi.yml
  format: yaml
  label: Sendoso Campaigns API
  slug: sendoso-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendoso/openapi/sendoso-campaigns-api-openapi.yml
- filename: sendoso-sends-api-openapi.yml
  format: yaml
  label: Sendoso Sends API
  slug: sendoso-sends-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendoso/openapi/sendoso-sends-api-openapi.yml
- filename: sendoso-smartsend-api-openapi.yml
  format: yaml
  label: Sendoso Smart Send API
  slug: sendoso-smartsend-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendoso/openapi/sendoso-smartsend-api-openapi.yml
- filename: sendoso-teams-api-openapi.yml
  format: yaml
  label: Sendoso Teams API
  slug: sendoso-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendoso/openapi/sendoso-teams-api-openapi.yml
- filename: sendoso-users-api-openapi.yml
  format: yaml
  label: Sendoso Users API
  slug: sendoso-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendoso/openapi/sendoso-users-api-openapi.yml
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Any action, tool call, or instruction initiated through an AI client or agent using Customer user credentials, including through use of the Sendoso MCP Service, carries the full legal authority of that user.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: allowed
    text: any financial charges, send triggers, or campaign modifications executed via an Model Context Protocol (MCP) tool call are deemed fully authorized, binding Customer transactions
  ai_use:
    stance: allowed
    text: You authorize Sendoso and its third-party providers to process your AI Content to provide you with the AI Functions.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.sendoso.com/llms.txt
    x-probed: https://www.sendoso.com
  train_ai:
    stance: conditional
    text: Sendoso will not use, and we prohibit our third-party vendors, data sub-processors, and AI model providers from using your AI Content to train, fine-tune, or improve any generally-available foundational AI or machine-learning model.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Sendoso
provenance_date: '2026-11-10'
provider_name: Sendoso
provider_slug: sendoso
slug: sendoso-ai-preferences
source_date: '2026-11-10'
source_filename: sendoso-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.sendoso.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Sendoso\naid: sendoso\nurl: https://www.sendoso.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: Sendoso will not use, and we prohibit our third-party vendors, data sub-processors, and AI model providers\n    from using your AI Content to train, fine-tune, or improve any generally-available foundational AI or machine-learning\n    model.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: You authorize Sendoso and its third-party providers to process your AI Content to provide you with the AI\n    Functions.\nagent_onboarding:\n  stance: unstated\n\
  \  text: null\nagent_actions:\n  stance: conditional\n  text: Any action, tool call, or instruction initiated through an AI client or agent using Customer user credentials,\n    including through use of the Sendoso MCP Service, carries the full legal authority of that user.\nagent_purchases:\n  stance: allowed\n  text: any financial charges, send triggers, or campaign modifications executed via an Model Context Protocol (MCP)\n    tool call are deemed fully authorized, binding Customer transactions\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.sendoso.com/llms.txt\n  x-probed: https://www.sendoso.com\n"
source_yaml_url: https://artifacts.apis.io/sendoso/ai-preferences/sendoso-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
- agent_purchases
summary_line: 4 quoted statements, read from Sendoso's own page on 2026-11-10.
synthetic: false
tags:
- Corporate Gifting
- Direct Mail
- Sales Engagement
- Marketing Automation
- CRM Integration
- E Gifts
- Swag and Merchandise
- Fulfillment
- Employee Recognition
- Account Based Marketing
- SCIM Provisioning
- Webhook
- A2A
- Gifting
- B2B
- Sales Enablement
- Artificial Intelligence
- Personalization
---
