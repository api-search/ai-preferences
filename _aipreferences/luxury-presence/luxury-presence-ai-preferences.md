---
api_specs:
- filename: luxury-presence-agents-api-openapi.yml
  format: yaml
  label: Luxury Presence Agents API
  slug: luxury-presence-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/luxury-presence/openapi/luxury-presence-agents-api-openapi.yml
- filename: luxury-presence-media-api-openapi.yml
  format: yaml
  label: Luxury Presence Media API
  slug: luxury-presence-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/luxury-presence/openapi/luxury-presence-media-api-openapi.yml
- filename: luxury-presence-offices-api-openapi.yml
  format: yaml
  label: Luxury Presence Offices API
  slug: luxury-presence-offices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/luxury-presence/openapi/luxury-presence-offices-api-openapi.yml
- filename: luxury-presence-teams-api-openapi.yml
  format: yaml
  label: Luxury Presence Teams API
  slug: luxury-presence-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/luxury-presence/openapi/luxury-presence-teams-api-openapi.yml
- filename: luxury-presence-webhooks-api-openapi.yml
  format: yaml
  label: Luxury Presence Webhooks API
  slug: luxury-presence-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/luxury-presence/openapi/luxury-presence-webhooks-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: unstated
    text: null
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: The Advertising Services may include artificial intelligence features that generate suggested campaign parameters
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.luxurypresence.com/llms.txt
    x-probed: https://www.luxurypresence.com
  train_ai:
    stance: conditional
    text: Luxury Presence may use your User Content to develop and improve our products and services
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Luxury Presence
provenance_date: '2026-11-10'
provider_name: Luxury Presence
provider_slug: luxury-presence
slug: luxury-presence-ai-preferences
source_date: '2026-11-10'
source_filename: luxury-presence-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.luxurypresence.com/legal/terms-of-service/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Luxury Presence\naid: luxury-presence\nurl: https://www.luxurypresence.com/legal/terms-of-service/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: conditional\n  text: Luxury Presence may use your User Content to develop and improve our products and services\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: The Advertising Services may include artificial intelligence features that generate suggested campaign parameters\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n\
  \  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.luxurypresence.com/llms.txt\n  x-probed: https://www.luxurypresence.com\n"
source_yaml_url: https://artifacts.apis.io/luxury-presence/ai-preferences/luxury-presence-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
summary_line: 2 quoted statements, read from Luxury Presence's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Vertical Software
- Real Estate
- PropTech
- CRM
- Marketing
- Websites
- Webhook
- Lead Generation
---
