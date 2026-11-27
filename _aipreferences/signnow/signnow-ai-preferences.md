---
api_specs:
- filename: signnow-authentication-api-openapi.yml
  format: yaml
  label: SignNow Authentication API
  slug: signnow-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signnow/openapi/signnow-authentication-api-openapi.yml
- filename: signnow-documents-api-openapi.yml
  format: yaml
  label: SignNow Documents API
  slug: signnow-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signnow/openapi/signnow-documents-api-openapi.yml
- filename: signnow-envelopes-api-openapi.yml
  format: yaml
  label: SignNow Envelopes API
  slug: signnow-envelopes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signnow/openapi/signnow-envelopes-api-openapi.yml
- filename: signnow-signing-api-openapi.yml
  format: yaml
  label: SignNow Signing API
  slug: signnow-signing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signnow/openapi/signnow-signing-api-openapi.yml
- filename: signnow-templates-api-openapi.yml
  format: yaml
  label: SignNow Templates API
  slug: signnow-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signnow/openapi/signnow-templates-api-openapi.yml
- filename: signnow-users-api-openapi.yml
  format: yaml
  label: SignNow Users API
  slug: signnow-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signnow/openapi/signnow-users-api-openapi.yml
- filename: signnow-webhooks-api-openapi.yml
  format: yaml
  label: SignNow Webhooks API
  slug: signnow-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signnow/openapi/signnow-webhooks-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use any automated system, including robots, spiders, or offline readers, to access or operate the Services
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
    llms_txt_url: https://www.signnow.com/llms.txt
    x-probed: https://www.signnow.com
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
name: SignNow
provenance_date: '2026-11-10'
provider_name: SignNow
provider_slug: signnow
slug: signnow-ai-preferences
source_date: '2026-11-10'
source_filename: signnow-ai-preferences.yml
source_heading: AI Preferences
source_page: https://legal.signnow.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: SignNow\naid: signnow\nurl: https://legal.signnow.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use any automated system, including robots, spiders, or offline readers, to access or operate the Services\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.signnow.com/llms.txt\n\
  \  x-probed: https://www.signnow.com\n"
source_yaml_url: https://artifacts.apis.io/signnow/ai-preferences/signnow-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from SignNow's own page on 2026-11-10.
synthetic: false
tags:
- E-Signature
- Document Management
- Workflow Automation
---
