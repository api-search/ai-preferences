---
api_specs:
- filename: hourtick-account-api-openapi.yml
  format: yaml
  label: Hourtick Account API
  slug: hourtick-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hourtick/openapi/hourtick-account-api-openapi.yml
- filename: hourtick-agents-api-openapi.yml
  format: yaml
  label: Hourtick Agents API
  slug: hourtick-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hourtick/openapi/hourtick-agents-api-openapi.yml
- filename: hourtick-billing-api-openapi.yml
  format: yaml
  label: Hourtick Billing API
  slug: hourtick-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hourtick/openapi/hourtick-billing-api-openapi.yml
- filename: hourtick-catalog-api-openapi.yml
  format: yaml
  label: Hourtick Catalog API
  slug: hourtick-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hourtick/openapi/hourtick-catalog-api-openapi.yml
- filename: hourtick-chat-api-openapi.yml
  format: yaml
  label: Hourtick Chat API
  slug: hourtick-chat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hourtick/openapi/hourtick-chat-api-openapi.yml
- filename: hourtick-integrations-api-openapi.yml
  format: yaml
  label: Hourtick Integrations API
  slug: hourtick-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hourtick/openapi/hourtick-integrations-api-openapi.yml
- filename: hourtick-invoices-api-openapi.yml
  format: yaml
  label: Hourtick Invoices API
  slug: hourtick-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hourtick/openapi/hourtick-invoices-api-openapi.yml
- filename: hourtick-notes-and-files-api-openapi.yml
  format: yaml
  label: Hourtick Notes and files API
  slug: hourtick-notes-and-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hourtick/openapi/hourtick-notes-and-files-api-openapi.yml
- filename: hourtick-reports-api-openapi.yml
  format: yaml
  label: Hourtick Reports API
  slug: hourtick-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hourtick/openapi/hourtick-reports-api-openapi.yml
- filename: hourtick-tasks-api-openapi.yml
  format: yaml
  label: Hourtick Tasks API
  slug: hourtick-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hourtick/openapi/hourtick-tasks-api-openapi.yml
- filename: hourtick-team-api-openapi.yml
  format: yaml
  label: Hourtick Team API
  slug: hourtick-team-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hourtick/openapi/hourtick-team-api-openapi.yml
- filename: hourtick-time-api-openapi.yml
  format: yaml
  label: Hourtick Time API
  slug: hourtick-time-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hourtick/openapi/hourtick-time-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: conditional
    text: an agent works with a member's permissions and its own token, and you're responsible for what it does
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
    llms_txt_url: https://hourtick.com/llms.txt
    x-probed: https://hourtick.com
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
name: Hourtick
provenance_date: '2026-11-09'
provider_name: Hourtick
provider_slug: hourtick
slug: hourtick-ai-preferences
source_date: '2026-11-09'
source_filename: hourtick-ai-preferences.yml
source_heading: AI Preferences
source_page: https://hourtick.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Hourtick\naid: hourtick\nurl: https://hourtick.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: an agent works with a member's permissions and its own token, and you're responsible for what it does\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://hourtick.com/llms.txt\n  x-probed:\
  \ https://hourtick.com\n"
source_yaml_url: https://artifacts.apis.io/hourtick/ai-preferences/hourtick-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Hourtick's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Collaboration
- Artificial Intelligence
- Time Tracking
- Project Management
---
