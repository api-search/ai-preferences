---
api_specs:
- filename: fingoal-enrichment-api-openapi.yml
  format: yaml
  label: FinGoal Enrichment API
  slug: fingoal-enrichment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fingoal/openapi/fingoal-enrichment-api-openapi.yml
- filename: fingoal-user-tagging-api-openapi.yml
  format: yaml
  label: FinGoal User Tagging API
  slug: fingoal-user-tagging-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fingoal/openapi/fingoal-user-tagging-api-openapi.yml
- filename: fingoal-webhook-configurations-api-openapi.yml
  format: yaml
  label: FinGoal Webhook Configurations API
  slug: fingoal-webhook-configurations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fingoal/openapi/fingoal-webhook-configurations-api-openapi.yml
- filename: fingoal-client-management-api-openapi.yml
  format: yaml
  label: FinGoal Client Management API
  slug: fingoal-client-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fingoal/openapi/fingoal-client-management-api-openapi.yml
- filename: fingoal-fastlink-api-openapi.yml
  format: yaml
  label: FinGoal Fastlink API
  slug: fingoal-fastlink-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fingoal/openapi/fingoal-fastlink-api-openapi.yml
- filename: fingoal-webhooks-api-openapi.yml
  format: yaml
  label: FinGoal Webhooks API
  slug: fingoal-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fingoal/openapi/fingoal-webhooks-api-openapi.yml
- filename: fingoal-oauth-api-openapi.yml
  format: yaml
  label: FinGoal OAUTH API
  slug: fingoal-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fingoal/openapi/fingoal-oauth-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use any robot, spider, scraper, deep link or other similar automated data gathering or extraction tools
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
    llms_txt_url: null
    x-probed: https://fingoal.com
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
name: FinGoal
provenance_date: '2026-11-09'
provider_name: FinGoal
provider_slug: fingoal
slug: fingoal-ai-preferences
source_date: '2026-11-09'
source_filename: fingoal-ai-preferences.yml
source_heading: AI Preferences
source_page: https://fingoal.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: FinGoal\naid: fingoal\nurl: https://fingoal.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use any robot, spider, scraper, deep link or other similar automated data gathering or extraction tools\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://fingoal.com\n"
source_yaml_url: https://artifacts.apis.io/fingoal/ai-preferences/fingoal-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from FinGoal's own page on 2026-11-09.
synthetic: false
tags:
- Financial Services
- Fintech
- Transaction Enrichment
- Data Enrichment
- Personal Financial Management
- Banking
- Categorization
- Webhook
---
