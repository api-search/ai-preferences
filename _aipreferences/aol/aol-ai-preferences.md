---
api_specs:
- filename: aol-openid-connect-api-openapi.yml
  format: yaml
  label: AOL OpenID Connect API
  slug: aol-openid-connect-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aol/openapi/aol-openid-connect-api-openapi.yml
- filename: aol-oauth2-api-openapi.yml
  format: yaml
  label: AOL O Auth2 API
  slug: aol-oauth2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aol/openapi/aol-oauth2-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: access or collect data, or attempt to access or collect data, from our Services using any automated means, devices, programs, algorithms or methodologies
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: Some of our Services may have features and functionality powered by our trusted third-party AI providers
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.aol.com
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
name: AOL
provenance_date: '2026-11-09'
provider_name: AOL
provider_slug: aol
slug: aol-ai-preferences
source_date: '2026-11-09'
source_filename: aol-ai-preferences.yml
source_heading: AI Preferences
source_page: https://legal.aol.com/terms/index.html
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: AOL\naid: aol\nurl: https://legal.aol.com/terms/index.html\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Some of our Services may have features and functionality powered by our trusted third-party AI providers\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: access or collect data, or attempt to access or collect data, from our Services using any automated means,\n    devices, programs, algorithms or methodologies\nagent_purchases:\n\
  \  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.aol.com\n"
source_yaml_url: https://artifacts.apis.io/aol/ai-preferences/aol-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from AOL's own page on 2026-11-09.
synthetic: false
tags:
- Digital Media
- News
- Entertainment
- Advertising
- Identity
- OpenID Connect
- Authentication
- Email
- Consumer Internet
- Fortune 1000
---
