---
api_specs:
- filename: descope-apps-api-openapi.yml
  format: yaml
  label: Descope Apps API
  slug: descope-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/descope/openapi/descope-apps-api-openapi.yml
- filename: descope-auth-api-openapi.yml
  format: yaml
  label: Descope Auth API
  slug: descope-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/descope/openapi/descope-auth-api-openapi.yml
- filename: descope-custom-attributes-api-openapi.yml
  format: yaml
  label: Descope Custom Attributes API
  slug: descope-custom-attributes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/descope/openapi/descope-custom-attributes-api-openapi.yml
- filename: descope-email-api-openapi.yml
  format: yaml
  label: Descope Email API
  slug: descope-email-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/descope/openapi/descope-email-api-openapi.yml
- filename: descope-embedded-link-api-openapi.yml
  format: yaml
  label: Descope Embedded Link API
  slug: descope-embedded-link-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/descope/openapi/descope-embedded-link-api-openapi.yml
- filename: descope-fedcm-api-openapi.yml
  format: yaml
  label: Descope Fedcm API
  slug: descope-fedcm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/descope/openapi/descope-fedcm-api-openapi.yml
- filename: descope-instant-message-im-api-openapi.yml
  format: yaml
  label: Descope Instant Message (IM) API
  slug: descope-instant-message-im-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/descope/openapi/descope-instant-message-im-api-openapi.yml
- filename: descope-keys-api-openapi.yml
  format: yaml
  label: Descope Keys API
  slug: descope-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/descope/openapi/descope-keys-api-openapi.yml
- filename: descope-mgmt-api-openapi.yml
  format: yaml
  label: Descope Mgmt API
  slug: descope-mgmt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/descope/openapi/descope-mgmt-api-openapi.yml
- filename: descope-scim-api-openapi.yml
  format: yaml
  label: Descope Scim API
  slug: descope-scim-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/descope/openapi/descope-scim-api-openapi.yml
- filename: descope-text-message-sms-api-openapi.yml
  format: yaml
  label: Descope Text Message (SMS) API
  slug: descope-text-message-sms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/descope/openapi/descope-text-message-sms-api-openapi.yml
- filename: descope-verification-api-openapi.yml
  format: yaml
  label: Descope Verification API
  slug: descope-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/descope/openapi/descope-verification-api-openapi.yml
- filename: descope-voice-message-phone-api-openapi.yml
  format: yaml
  label: Descope Voice Message (Phone) API
  slug: descope-voice-message-phone-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/descope/openapi/descope-voice-message-phone-api-openapi.yml
- filename: descope-well-known-api-openapi.yml
  format: yaml
  label: Descope .well Known API
  slug: descope-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/descope/openapi/descope-well-known-api-openapi.yml
- filename: descope-oauth2-api-openapi.yml
  format: yaml
  label: Descope Oauth2 API
  slug: descope-oauth2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/descope/openapi/descope-oauth2-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: including by using any robot, spider, site search or retrieval application, or other manual or automatic device or process to retrieve, index, or data-mine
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
    content_signals: true
    llms_txt_url: https://www.descope.com/llms.txt
    x-probed: https://www.descope.com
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
name: Descope
provenance_date: '2026-11-09'
provider_name: Descope
provider_slug: descope
slug: descope-ai-preferences
source_date: '2026-11-09'
source_filename: descope-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.descope.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Descope\naid: descope\nurl: https://www.descope.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: including by using any robot, spider, site search or retrieval application, or other manual or automatic\n    device or process to retrieve, index, or data-mine\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n\
  \  llms_txt_url: https://www.descope.com/llms.txt\n  x-probed: https://www.descope.com\n"
source_yaml_url: https://artifacts.apis.io/descope/ai-preferences/descope-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Descope's own page on 2026-11-09.
synthetic: false
tags:
- Authentication
- Identity
- CIAM
- Passwordless
- Passkeys
- MFA
- SSO
- OAuth
- OpenID Connect
- SAML
- SCIM
- Authorization
- FGA
- Agentic Identity
- MCP
- Identity Federation
---
