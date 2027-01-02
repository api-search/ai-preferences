---
api_specs:
- filename: lemlist-campaigns-api-openapi.yml
  format: yaml
  label: lemlist Campaigns API
  slug: lemlist-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lemlist/openapi/lemlist-campaigns-api-openapi.yml
- filename: lemlist-sequences-api-openapi.yml
  format: yaml
  label: lemlist Sequences API
  slug: lemlist-sequences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lemlist/openapi/lemlist-sequences-api-openapi.yml
- filename: lemlist-leads-api-openapi.yml
  format: yaml
  label: lemlist Leads API
  slug: lemlist-leads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lemlist/openapi/lemlist-leads-api-openapi.yml
- filename: lemlist-people-database-api-openapi.yml
  format: yaml
  label: lemlist People Database API
  slug: lemlist-people-database-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lemlist/openapi/lemlist-people-database-api-openapi.yml
- filename: lemlist-enrich-api-openapi.yml
  format: yaml
  label: lemlist Enrich API
  slug: lemlist-enrich-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lemlist/openapi/lemlist-enrich-api-openapi.yml
- filename: lemlist-inbox-api-openapi.yml
  format: yaml
  label: lemlist Inbox API
  slug: lemlist-inbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lemlist/openapi/lemlist-inbox-api-openapi.yml
- filename: lemlist-contacts-api-openapi.yml
  format: yaml
  label: lemlist Contacts API
  slug: lemlist-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lemlist/openapi/lemlist-contacts-api-openapi.yml
- filename: lemlist-companies-api-openapi.yml
  format: yaml
  label: lemlist Companies API
  slug: lemlist-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lemlist/openapi/lemlist-companies-api-openapi.yml
- filename: lemlist-signal-agents-api-openapi.yml
  format: yaml
  label: lemlist Signal Agents API
  slug: lemlist-signal-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lemlist/openapi/lemlist-signal-agents-api-openapi.yml
- filename: lemlist-webhooks-api-openapi.yml
  format: yaml
  label: lemlist Webhooks API
  slug: lemlist-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lemlist/openapi/lemlist-webhooks-api-openapi.yml
- filename: lemlist-unsubscribes-api-openapi.yml
  format: yaml
  label: lemlist Unsubscribes API
  slug: lemlist-unsubscribes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lemlist/openapi/lemlist-unsubscribes-api-openapi.yml
- filename: lemlist-schedules-api-openapi.yml
  format: yaml
  label: lemlist Schedules API
  slug: lemlist-schedules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lemlist/openapi/lemlist-schedules-api-openapi.yml
- filename: lemlist-tasks-api-openapi.yml
  format: yaml
  label: lemlist Tasks API
  slug: lemlist-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lemlist/openapi/lemlist-tasks-api-openapi.yml
- filename: lemlist-activities-api-openapi.yml
  format: yaml
  label: lemlist Activities API
  slug: lemlist-activities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lemlist/openapi/lemlist-activities-api-openapi.yml
- filename: lemlist-team-api-openapi.yml
  format: yaml
  label: lemlist Team API
  slug: lemlist-team-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lemlist/openapi/lemlist-team-api-openapi.yml
- filename: lemlist-users-api-openapi.yml
  format: yaml
  label: lemlist Users API
  slug: lemlist-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lemlist/openapi/lemlist-users-api-openapi.yml
- filename: lemlist-email-accounts-api-openapi.yml
  format: yaml
  label: lemlist Email Accounts API
  slug: lemlist-email-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lemlist/openapi/lemlist-email-accounts-api-openapi.yml
- filename: lemlist-lemwarm-api-openapi.yml
  format: yaml
  label: lemlist Lemwarm API
  slug: lemlist-lemwarm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lemlist/openapi/lemlist-lemwarm-api-openapi.yml
- filename: lemlist-deliverability-alerts-api-openapi.yml
  format: yaml
  label: lemlist Deliverability Alerts API
  slug: lemlist-deliverability-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lemlist/openapi/lemlist-deliverability-alerts-api-openapi.yml
- filename: lemlist-fields-api-openapi.yml
  format: yaml
  label: lemlist Fields API
  slug: lemlist-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lemlist/openapi/lemlist-fields-api-openapi.yml
- filename: lemlist-stats-api-openapi.yml
  format: yaml
  label: lemlist Stats API
  slug: lemlist-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lemlist/openapi/lemlist-stats-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: conditional
    text: use data mining techniques, robots or similar data gathering and extraction tools, except via the official API and MCP, within their limitations, and never for bulk data extraction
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
    x-probed: https://www.lemlist.com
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
name: lemlist
provenance_date: '2026-11-09'
provider_name: lemlist
provider_slug: lemlist
slug: lemlist-ai-preferences
source_date: '2026-11-09'
source_filename: lemlist-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.lemlist.com/legal/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: lemlist\naid: lemlist\nurl: https://www.lemlist.com/legal/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: use data mining techniques, robots or similar data gathering and extraction tools, except via the official\n    API and MCP, within their limitations, and never for bulk data extraction\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header:\
  \ false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.lemlist.com\n"
source_yaml_url: https://artifacts.apis.io/lemlist/ai-preferences/lemlist-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from lemlist's own page on 2026-11-09.
synthetic: false
tags:
- Email Outreach
- Sales Engagement
- Cold Email
- Sales Automation
- LinkedIn Outreach
- Lead Generation
- Data Enrichment
- Deliverability
- CRM
- Multi-channel Messaging
- Webhook
- MCP
- A2A
---
