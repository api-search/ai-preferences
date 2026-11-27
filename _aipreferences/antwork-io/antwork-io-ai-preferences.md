---
api_specs:
- filename: antwork-io-accounts-api-openapi.yml
  format: yaml
  label: Antwork Accounts API
  slug: antwork-io-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/antwork-io/openapi/antwork-io-accounts-api-openapi.yml
- filename: antwork-io-analytics-api-openapi.yml
  format: yaml
  label: Antwork Analytics API
  slug: antwork-io-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/antwork-io/openapi/antwork-io-analytics-api-openapi.yml
- filename: antwork-io-campaigns-api-openapi.yml
  format: yaml
  label: Antwork Campaigns API
  slug: antwork-io-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/antwork-io/openapi/antwork-io-campaigns-api-openapi.yml
- filename: antwork-io-media-api-openapi.yml
  format: yaml
  label: Antwork Media API
  slug: antwork-io-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/antwork-io/openapi/antwork-io-media-api-openapi.yml
- filename: antwork-io-platforms-api-openapi.yml
  format: yaml
  label: Antwork Platforms API
  slug: antwork-io-platforms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/antwork-io/openapi/antwork-io-platforms-api-openapi.yml
- filename: antwork-io-posts-api-openapi.yml
  format: yaml
  label: Antwork Posts API
  slug: antwork-io-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/antwork-io/openapi/antwork-io-posts-api-openapi.yml
- filename: antwork-io-usage-api-openapi.yml
  format: yaml
  label: Antwork Usage API
  slug: antwork-io-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/antwork-io/openapi/antwork-io-usage-api-openapi.yml
- filename: antwork-io-workspaces-api-openapi.yml
  format: yaml
  label: Antwork Workspaces API
  slug: antwork-io-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/antwork-io/openapi/antwork-io-workspaces-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Use automated systems to access the Service in a manner that sends more request messages than a human can reasonably produce
  agent_onboarding:
    stance: prohibited
    text: Create accounts in bulk or through automated sign-ups
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: unstated
    text: Antwork does not run AI models for you. Drafting happens in the AI assistant you connect, under that provider's own terms and plan.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://antwork.io/llms.txt
    x-probed: https://antwork.io
  train_ai:
    stance: conditional
    text: use, store, and process your content solely for the purpose of providing the Service to you
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Antwork
provenance_date: '2026-11-09'
provider_name: Antwork
provider_slug: antwork-io
slug: antwork-io-ai-preferences
source_date: '2026-11-09'
source_filename: antwork-io-ai-preferences.yml
source_heading: AI Preferences
source_page: https://antwork.io/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Antwork\naid: antwork-io\nurl: https://antwork.io/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: use, store, and process your content solely for the purpose of providing the Service to you\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: Antwork does not run AI models for you. Drafting happens in the AI assistant you connect, under that provider's\n    own terms and plan.\nagent_onboarding:\n  stance: prohibited\n  text: Create accounts in bulk or through automated sign-ups\nagent_actions:\n  stance: conditional\n  text: Use automated systems\
  \ to access the Service in a manner that sends more request messages than a human can\n    reasonably produce\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://antwork.io/llms.txt\n  x-probed: https://antwork.io\n"
source_yaml_url: https://artifacts.apis.io/antwork-io/ai-preferences/antwork-io-ai-preferences.yml
stated_fields:
- train_ai
- agent_onboarding
- agent_actions
summary_line: 3 quoted statements, read from Antwork's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Social Media
- Automation
- Scheduler
- Marketing
---
