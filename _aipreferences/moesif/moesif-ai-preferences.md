---
api_specs:
- filename: moesif-applications-api-openapi.yml
  format: yaml
  label: Moesif Applications API
  slug: moesif-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moesif/openapi/moesif-applications-api-openapi.yml
- filename: moesif-balance-transactions-api-openapi.yml
  format: yaml
  label: Moesif Balance Transactions API
  slug: moesif-balance-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moesif/openapi/moesif-balance-transactions-api-openapi.yml
- filename: moesif-billing-meters-api-openapi.yml
  format: yaml
  label: Moesif Billing Meters API
  slug: moesif-billing-meters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moesif/openapi/moesif-billing-meters-api-openapi.yml
- filename: moesif-billing-reports-api-openapi.yml
  format: yaml
  label: Moesif Billing Reports API
  slug: moesif-billing-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moesif/openapi/moesif-billing-reports-api-openapi.yml
- filename: moesif-cohorts-api-openapi.yml
  format: yaml
  label: Moesif Cohorts API
  slug: moesif-cohorts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moesif/openapi/moesif-cohorts-api-openapi.yml
- filename: moesif-companies-api-openapi.yml
  format: yaml
  label: Moesif Companies API
  slug: moesif-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moesif/openapi/moesif-companies-api-openapi.yml
- filename: moesif-dashboards-api-openapi.yml
  format: yaml
  label: Moesif Dashboards API
  slug: moesif-dashboards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moesif/openapi/moesif-dashboards-api-openapi.yml
- filename: moesif-email-templates-api-openapi.yml
  format: yaml
  label: Moesif Email Templates API
  slug: moesif-email-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moesif/openapi/moesif-email-templates-api-openapi.yml
- filename: moesif-governance-rules-api-openapi.yml
  format: yaml
  label: Moesif Governance Rules API
  slug: moesif-governance-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moesif/openapi/moesif-governance-rules-api-openapi.yml
- filename: moesif-metrics-api-openapi.yml
  format: yaml
  label: Moesif Metrics API
  slug: moesif-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moesif/openapi/moesif-metrics-api-openapi.yml
- filename: moesif-product-catalog-api-openapi.yml
  format: yaml
  label: Moesif Product Catalog API
  slug: moesif-product-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moesif/openapi/moesif-product-catalog-api-openapi.yml
- filename: moesif-properties-api-openapi.yml
  format: yaml
  label: Moesif Properties API
  slug: moesif-properties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moesif/openapi/moesif-properties-api-openapi.yml
- filename: moesif-subscriptions-api-openapi.yml
  format: yaml
  label: Moesif Subscriptions API
  slug: moesif-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moesif/openapi/moesif-subscriptions-api-openapi.yml
- filename: moesif-users-api-openapi.yml
  format: yaml
  label: Moesif Users API
  slug: moesif-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moesif/openapi/moesif-users-api-openapi.yml
- filename: moesif-workspaces-api-openapi.yml
  format: yaml
  label: Moesif Workspaces API
  slug: moesif-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moesif/openapi/moesif-workspaces-api-openapi.yml
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use any automated tool (e.g., robots, spiders) to access or use our Services or to store, copy, modify, distribute, or resell any Service Content
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: AI processing is performed solely to deliver the requested output and to operate and maintain the Service in accordance with these Terms and applicable data protection laws.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.moesif.com/llms.txt
    x-probed: https://www.moesif.com
  train_ai:
    stance: prohibited
    text: Your prompts and AI responses are not used for training.
  train_genai:
    stance: prohibited
    text: Your prompts and AI responses are not used for training.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Moesif
provenance_date: '2026-11-10'
provider_name: Moesif
provider_slug: moesif
slug: moesif-ai-preferences
source_date: '2026-11-10'
source_filename: moesif-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.moesif.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Moesif\naid: moesif\nurl: https://www.moesif.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Your prompts and AI responses are not used for training.\ntrain_genai:\n  stance: prohibited\n  text: Your prompts and AI responses are not used for training.\nai_use:\n  stance: conditional\n  text: AI processing is performed solely to deliver the requested output and to operate and maintain the Service\n    in accordance with these Terms and applicable data protection laws.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use any automated\
  \ tool (e.g., robots, spiders) to access or use our Services or to store, copy, modify,\n    distribute, or resell any Service Content\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.moesif.com/llms.txt\n  x-probed: https://www.moesif.com\n"
source_yaml_url: https://artifacts.apis.io/moesif/ai-preferences/moesif-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
- agent_actions
summary_line: 4 quoted statements, read from Moesif's own page on 2026-11-10.
synthetic: false
tags:
- Analytics
- Monitoring
- Monetization
- Governance
- Observability
- Billing
- AI Agents
- LLM Analytics
- OpenTelemetry
- Developer Portal
- Platform
- Insights
- Developer Tools
---
