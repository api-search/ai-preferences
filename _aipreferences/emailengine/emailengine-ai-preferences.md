---
api_specs:
- filename: emailengine-account-api-openapi.yml
  format: yaml
  label: EmailEngine Account API
  slug: emailengine-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emailengine/openapi/emailengine-account-api-openapi.yml
- filename: emailengine-accounts-api-openapi.yml
  format: yaml
  label: EmailEngine Accounts API
  slug: emailengine-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emailengine/openapi/emailengine-accounts-api-openapi.yml
- filename: emailengine-autoconfig-api-openapi.yml
  format: yaml
  label: EmailEngine Autoconfig API
  slug: emailengine-autoconfig-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emailengine/openapi/emailengine-autoconfig-api-openapi.yml
- filename: emailengine-deliverytest-api-openapi.yml
  format: yaml
  label: EmailEngine Deliverytest API
  slug: emailengine-deliverytest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emailengine/openapi/emailengine-deliverytest-api-openapi.yml
- filename: emailengine-gateways-api-openapi.yml
  format: yaml
  label: EmailEngine Gateways API
  slug: emailengine-gateways-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emailengine/openapi/emailengine-gateways-api-openapi.yml
- filename: emailengine-license-api-openapi.yml
  format: yaml
  label: EmailEngine License API
  slug: emailengine-license-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emailengine/openapi/emailengine-license-api-openapi.yml
- filename: emailengine-logs-api-openapi.yml
  format: yaml
  label: EmailEngine Logs API
  slug: emailengine-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emailengine/openapi/emailengine-logs-api-openapi.yml
- filename: emailengine-outbox-api-openapi.yml
  format: yaml
  label: EmailEngine Outbox API
  slug: emailengine-outbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emailengine/openapi/emailengine-outbox-api-openapi.yml
- filename: emailengine-stats-api-openapi.yml
  format: yaml
  label: EmailEngine Stats API
  slug: emailengine-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emailengine/openapi/emailengine-stats-api-openapi.yml
- filename: emailengine-templates-api-openapi.yml
  format: yaml
  label: EmailEngine Templates API
  slug: emailengine-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emailengine/openapi/emailengine-templates-api-openapi.yml
- filename: emailengine-tokens-api-openapi.yml
  format: yaml
  label: EmailEngine Tokens API
  slug: emailengine-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emailengine/openapi/emailengine-tokens-api-openapi.yml
- filename: emailengine-webhookroutes-api-openapi.yml
  format: yaml
  label: EmailEngine Webhookroutes API
  slug: emailengine-webhookroutes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emailengine/openapi/emailengine-webhookroutes-api-openapi.yml
- filename: emailengine-oauth2-api-openapi.yml
  format: yaml
  label: EmailEngine Oauth2 API
  slug: emailengine-oauth2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emailengine/openapi/emailengine-oauth2-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use any robot, spider, or other automatic device, process, or means to access Service for any purpose, including monitoring or copying any of the material on Service.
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
    llms_txt_url: https://emailengine.app/llms.txt
    x-probed: https://www.emailengine.app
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
name: EmailEngine
provenance_date: '2026-11-09'
provider_name: EmailEngine
provider_slug: emailengine
slug: emailengine-ai-preferences
source_date: '2026-11-09'
source_filename: emailengine-ai-preferences.yml
source_heading: AI Preferences
source_page: https://postalsys.com/tos
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: EmailEngine\naid: emailengine\nurl: https://postalsys.com/tos\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use any robot, spider, or other automatic device, process, or means to access Service for any purpose, including\n    monitoring or copying any of the material on Service.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url:\
  \ null\n  llms_txt_url: https://emailengine.app/llms.txt\n  x-probed: https://www.emailengine.app\n"
source_yaml_url: https://artifacts.apis.io/emailengine/ai-preferences/emailengine-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from EmailEngine's own page on 2026-11-09.
synthetic: false
tags:
- Email
- Email API
- IMAP
- SMTP
- Webhook
---
