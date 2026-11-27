---
api_specs:
- filename: timescale-analytics-api-openapi.yml
  format: yaml
  label: Timescale Analytics API
  slug: timescale-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/timescale/openapi/timescale-analytics-api-openapi.yml
- filename: timescale-auth-api-openapi.yml
  format: yaml
  label: Timescale Auth API
  slug: timescale-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/timescale/openapi/timescale-auth-api-openapi.yml
- filename: timescale-feedback-api-openapi.yml
  format: yaml
  label: Timescale Feedback API
  slug: timescale-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/timescale/openapi/timescale-feedback-api-openapi.yml
- filename: timescale-health-api-openapi.yml
  format: yaml
  label: Timescale Health API
  slug: timescale-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/timescale/openapi/timescale-health-api-openapi.yml
- filename: timescale-invites-api-openapi.yml
  format: yaml
  label: Timescale Invites API
  slug: timescale-invites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/timescale/openapi/timescale-invites-api-openapi.yml
- filename: timescale-pricing-api-openapi.yml
  format: yaml
  label: Timescale Pricing API
  slug: timescale-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/timescale/openapi/timescale-pricing-api-openapi.yml
- filename: timescale-projects-api-openapi.yml
  format: yaml
  label: Timescale Projects API
  slug: timescale-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/timescale/openapi/timescale-projects-api-openapi.yml
- filename: timescale-read-replica-sets-api-openapi.yml
  format: yaml
  label: Timescale Read Replica Sets API
  slug: timescale-read-replica-sets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/timescale/openapi/timescale-read-replica-sets-api-openapi.yml
- filename: timescale-services-api-openapi.yml
  format: yaml
  label: Timescale Services API
  slug: timescale-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/timescale/openapi/timescale-services-api-openapi.yml
- filename: timescale-spaces-api-openapi.yml
  format: yaml
  label: Timescale Spaces API
  slug: timescale-spaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/timescale/openapi/timescale-spaces-api-openapi.yml
- filename: timescale-vpcs-api-openapi.yml
  format: yaml
  label: Timescale VP Cs API
  slug: timescale-vpcs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/timescale/openapi/timescale-vpcs-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: to make connections to any users, hosts, or networks unless the Customer has permission to communicate with them (such network abuses to include without limitation monitoring or crawling
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: allowed
    text: The Customer may, from time to time, make Orders from Tiger Data, including automatically by using APIs of the Cloud Services or through the Site.
  ai_use:
    stance: conditional
    text: By choosing to opt-in, enabling and using AI Features (such as AI Chat and others), Customer agrees that Tiger Data may share certain data with third parties to facilitate the provision of AI Features
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.tigerdata.com/llms.txt
    x-probed: https://www.tigerdata.com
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
name: Timescale
provenance_date: '2026-11-10'
provider_name: Timescale
provider_slug: timescale
slug: timescale-ai-preferences
source_date: '2026-11-10'
source_filename: timescale-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.tigerdata.com/legal/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Timescale\naid: timescale\nurl: https://www.tigerdata.com/legal/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: By choosing to opt-in, enabling and using AI Features (such as AI Chat and others), Customer agrees that\n    Tiger Data may share certain data with third parties to facilitate the provision of AI Features\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: to make connections to any users, hosts, or networks unless the Customer\
  \ has permission to communicate with\n    them (such network abuses to include without limitation monitoring or crawling\nagent_purchases:\n  stance: allowed\n  text: The Customer may, from time to time, make Orders from Tiger Data, including automatically by using APIs\n    of the Cloud Services or through the Site.\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.tigerdata.com/llms.txt\n  x-probed: https://www.tigerdata.com\n"
source_yaml_url: https://artifacts.apis.io/timescale/ai-preferences/timescale-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
- agent_purchases
summary_line: 3 quoted statements, read from Timescale's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Database
- PostgreSQL
- Time Series
- Analytics
- Cloud Infrastructure
- Data Platform
- Vector Search
- Developer Tools
- Open Source
---
