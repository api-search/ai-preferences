---
api_specs:
- filename: eventxtra-attendee-api-openapi.yml
  format: yaml
  label: EventX Attendee API
  slug: eventxtra-attendee-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eventxtra/openapi/eventxtra-attendee-api-openapi.yml
- filename: eventxtra-auth-api-openapi.yml
  format: yaml
  label: EventX Auth API
  slug: eventxtra-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eventxtra/openapi/eventxtra-auth-api-openapi.yml
- filename: eventxtra-custom-field-api-openapi.yml
  format: yaml
  label: EventX Custom Field API
  slug: eventxtra-custom-field-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eventxtra/openapi/eventxtra-custom-field-api-openapi.yml
- filename: eventxtra-event-api-openapi.yml
  format: yaml
  label: EventX Event API
  slug: eventxtra-event-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eventxtra/openapi/eventxtra-event-api-openapi.yml
- filename: eventxtra-event-webhook-api-openapi.yml
  format: yaml
  label: EventX Event Webhook API
  slug: eventxtra-event-webhook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eventxtra/openapi/eventxtra-event-webhook-api-openapi.yml
- filename: eventxtra-invoice-api-openapi.yml
  format: yaml
  label: EventX Invoice API
  slug: eventxtra-invoice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eventxtra/openapi/eventxtra-invoice-api-openapi.yml
- filename: eventxtra-media-api-openapi.yml
  format: yaml
  label: EventX Media API
  slug: eventxtra-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eventxtra/openapi/eventxtra-media-api-openapi.yml
- filename: eventxtra-order-api-openapi.yml
  format: yaml
  label: EventX Order API
  slug: eventxtra-order-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eventxtra/openapi/eventxtra-order-api-openapi.yml
- filename: eventxtra-outreach-api-openapi.yml
  format: yaml
  label: EventX Outreach API
  slug: eventxtra-outreach-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eventxtra/openapi/eventxtra-outreach-api-openapi.yml
- filename: eventxtra-public-api-api-openapi.yml
  format: yaml
  label: EventX Public API
  slug: eventxtra-public-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eventxtra/openapi/eventxtra-public-api-api-openapi.yml
- filename: eventxtra-registration-form-api-openapi.yml
  format: yaml
  label: EventX Registration Form API
  slug: eventxtra-registration-form-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eventxtra/openapi/eventxtra-registration-form-api-openapi.yml
- filename: eventxtra-registration-order-api-openapi.yml
  format: yaml
  label: EventX Registration Order API
  slug: eventxtra-registration-order-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eventxtra/openapi/eventxtra-registration-order-api-openapi.yml
- filename: eventxtra-registration-service-api-openapi.yml
  format: yaml
  label: EventX Registration Service API
  slug: eventxtra-registration-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eventxtra/openapi/eventxtra-registration-service-api-openapi.yml
- filename: eventxtra-salesforce-api-openapi.yml
  format: yaml
  label: EventX Salesforce API
  slug: eventxtra-salesforce-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eventxtra/openapi/eventxtra-salesforce-api-openapi.yml
- filename: eventxtra-ticket-class-api-openapi.yml
  format: yaml
  label: EventX Ticket Class API
  slug: eventxtra-ticket-class-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eventxtra/openapi/eventxtra-ticket-class-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: No competitors or future competitors are permitted access to our website or Services, and any such access by third parties is unauthorized.
  agent_onboarding:
    stance: unstated
    text: null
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
    llms_txt_url: https://eventx.io/llms.txt
    x-probed: https://eventx.io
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
name: EventX
provenance_date: '2026-11-09'
provider_name: EventX
provider_slug: eventxtra
slug: eventxtra-ai-preferences
source_date: '2026-11-09'
source_filename: eventxtra-ai-preferences.yml
source_heading: AI Preferences
source_page: https://eventx.io/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: EventX\naid: eventxtra\nurl: https://eventx.io/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: No competitors or future competitors are permitted access to our website or Services, and any such access\n    by third parties is unauthorized.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url:\
  \ https://eventx.io/llms.txt\n  x-probed: https://eventx.io\n"
source_yaml_url: https://artifacts.apis.io/eventxtra/ai-preferences/eventxtra-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from EventX's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Event Management
- Event Registration
- Ticketing
- Check-in
- Event Marketing
- Virtual Events
- Webhook
- OpenAPI
- MCP
- Artificial Intelligence
- Hong Kong
- Asia Pacific
---
