---
api_specs:
- filename: total-expert-account-endpoints-api-openapi.yml
  format: yaml
  label: Total Expert Account Endpoints API
  slug: total-expert-account-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/total-expert/openapi/total-expert-account-endpoints-api-openapi.yml
- filename: total-expert-activity-endpoints-api-openapi.yml
  format: yaml
  label: Total Expert Activity Endpoints API
  slug: total-expert-activity-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/total-expert/openapi/total-expert-activity-endpoints-api-openapi.yml
- filename: total-expert-alm-leads-formerly-lead-opportunities-api-openapi.yml
  format: yaml
  label: Total Expert ALM Leads (formerly Lead Opportunities) API
  slug: total-expert-alm-leads-formerly-lead-opportunities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/total-expert/openapi/total-expert-alm-leads-formerly-lead-opportunities-api-openapi.yml
- filename: total-expert-authentication-api-openapi.yml
  format: yaml
  label: Total Expert Authentication API
  slug: total-expert-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/total-expert/openapi/total-expert-authentication-api-openapi.yml
- filename: total-expert-contact-endpoints-api-openapi.yml
  format: yaml
  label: Total Expert Contact Endpoints API
  slug: total-expert-contact-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/total-expert/openapi/total-expert-contact-endpoints-api-openapi.yml
- filename: total-expert-email-apis-api-openapi.yml
  format: yaml
  label: Total Expert Email APIs API
  slug: total-expert-email-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/total-expert/openapi/total-expert-email-apis-api-openapi.yml
- filename: total-expert-email-unsubscribes-api-openapi.yml
  format: yaml
  label: Total Expert Email Unsubscribes API
  slug: total-expert-email-unsubscribes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/total-expert/openapi/total-expert-email-unsubscribes-api-openapi.yml
- filename: total-expert-entities-api-openapi.yml
  format: yaml
  label: Total Expert Entities API
  slug: total-expert-entities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/total-expert/openapi/total-expert-entities-api-openapi.yml
- filename: total-expert-heartbeat-api-openapi.yml
  format: yaml
  label: Total Expert Heartbeat API
  slug: total-expert-heartbeat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/total-expert/openapi/total-expert-heartbeat-api-openapi.yml
- filename: total-expert-insight-endpoints-api-openapi.yml
  format: yaml
  label: Total Expert Insight Endpoints API
  slug: total-expert-insight-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/total-expert/openapi/total-expert-insight-endpoints-api-openapi.yml
- filename: total-expert-lead-opportunities-new-api-openapi.yml
  format: yaml
  label: Total Expert Lead Opportunities (New) API
  slug: total-expert-lead-opportunities-new-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/total-expert/openapi/total-expert-lead-opportunities-new-api-openapi.yml
- filename: total-expert-loan-endpoints-api-openapi.yml
  format: yaml
  label: Total Expert Loan Endpoints API
  slug: total-expert-loan-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/total-expert/openapi/total-expert-loan-endpoints-api-openapi.yml
- filename: total-expert-scenarios-api-openapi.yml
  format: yaml
  label: Total Expert Scenarios API
  slug: total-expert-scenarios-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/total-expert/openapi/total-expert-scenarios-api-openapi.yml
- filename: total-expert-schema-endpoints-api-openapi.yml
  format: yaml
  label: Total Expert Schema Endpoints API
  slug: total-expert-schema-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/total-expert/openapi/total-expert-schema-endpoints-api-openapi.yml
- filename: total-expert-sms-opting-api-openapi.yml
  format: yaml
  label: Total Expert SMS Opting API
  slug: total-expert-sms-opting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/total-expert/openapi/total-expert-sms-opting-api-openapi.yml
- filename: total-expert-user-endpoints-api-openapi.yml
  format: yaml
  label: Total Expert User Endpoints API
  slug: total-expert-user-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/total-expert/openapi/total-expert-user-endpoints-api-openapi.yml
- filename: total-expert-webhooks-api-openapi.yml
  format: yaml
  label: Total Expert Webhooks API
  slug: total-expert-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/total-expert/openapi/total-expert-webhooks-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: you agree to never use crawlers, rogue bots, site scrapers or any automated script/software or method that attempts to mine the listing content on your own or any other accounts in the system.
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
    x-probed: https://www.totalexpert.com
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
name: Total Expert
provenance_date: '2026-11-10'
provider_name: Total Expert
provider_slug: total-expert
slug: total-expert-ai-preferences
source_date: '2026-11-10'
source_filename: total-expert-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.totalexpert.com/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Total Expert\naid: total-expert\nurl: https://www.totalexpert.com/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: you agree to never use crawlers, rogue bots, site scrapers or any automated script/software or method that\n    attempts to mine the listing content on your own or any other accounts in the system.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header:\
  \ false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.totalexpert.com\n"
source_yaml_url: https://artifacts.apis.io/total-expert/ai-preferences/total-expert-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Total Expert's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Fintech
- CRM
- Marketing Automation
- Mortgage
- Banking
- Lending
- Customer Engagement
---
