---
api_specs:
- filename: whisperr-inc-dashboard-api-openapi.yml
  format: yaml
  label: Whisperr, Inc. Dashboard API
  slug: whisperr-inc-dashboard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whisperr-inc/openapi/whisperr-inc-dashboard-api-openapi.yml
- filename: whisperr-inc-decisioning-api-openapi.yml
  format: yaml
  label: Whisperr, Inc. Decisioning API
  slug: whisperr-inc-decisioning-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whisperr-inc/openapi/whisperr-inc-decisioning-api-openapi.yml
- filename: whisperr-inc-delivery-api-openapi.yml
  format: yaml
  label: Whisperr, Inc. Delivery API
  slug: whisperr-inc-delivery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whisperr-inc/openapi/whisperr-inc-delivery-api-openapi.yml
- filename: whisperr-inc-ingestion-api-openapi.yml
  format: yaml
  label: Whisperr, Inc. Ingestion API
  slug: whisperr-inc-ingestion-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whisperr-inc/openapi/whisperr-inc-ingestion-api-openapi.yml
- filename: whisperr-inc-internal-api-openapi.yml
  format: yaml
  label: Whisperr, Inc. Internal API
  slug: whisperr-inc-internal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whisperr-inc/openapi/whisperr-inc-internal-api-openapi.yml
- filename: whisperr-inc-system-api-openapi.yml
  format: yaml
  label: Whisperr, Inc. System API
  slug: whisperr-inc-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whisperr-inc/openapi/whisperr-inc-system-api-openapi.yml
- filename: whisperr-inc-users-api-openapi.yml
  format: yaml
  label: Whisperr, Inc. Users API
  slug: whisperr-inc-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whisperr-inc/openapi/whisperr-inc-users-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: coding agents that use the Whisperr MCP server can propose changes to Your code, for example in a pull request.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: The Platform generates Output automatically, with AI models.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: https://whisperr.net/llms.txt
    x-probed: https://whisperr.net
  train_ai:
    stance: conditional
    text: Whisperr does not use identifiable Customer Data to train or improve services provided to other customers. Whisperr uses only aggregated and de-identified data for that purpose.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Whisperr
provenance_date: '2026-11-10'
provider_name: Whisperr
provider_slug: whisperr-inc
slug: whisperr-inc-ai-preferences
source_date: '2026-11-10'
source_filename: whisperr-inc-ai-preferences.yml
source_heading: AI Preferences
source_page: https://whisperr.net/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Whisperr\naid: whisperr-inc\nurl: https://whisperr.net/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: Whisperr does not use identifiable Customer Data to train or improve services provided to other customers.\n    Whisperr uses only aggregated and de-identified data for that purpose.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: The Platform generates Output automatically, with AI models.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: coding agents that use the Whisperr MCP server can propose\
  \ changes to Your code, for example in a pull request.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://whisperr.net/llms.txt\n  x-probed: https://whisperr.net\n"
source_yaml_url: https://artifacts.apis.io/whisperr-inc/ai-preferences/whisperr-inc-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Whisperr's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Customer Retention
- Churn
- Marketing Automation
- Artificial Intelligence
- Software-as-a-Service
- Subscription
- Customer Engagement
- Event Ingestion
- Analytics
- Customer Data
- Email Delivery
- Agents
---
