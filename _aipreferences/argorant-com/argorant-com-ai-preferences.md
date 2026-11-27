---
api_specs:
- filename: argorant-com-account-api-openapi.yml
  format: yaml
  label: Argorant Account API
  slug: argorant-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argorant-com/openapi/argorant-com-account-api-openapi.yml
- filename: argorant-com-blocklist-api-openapi.yml
  format: yaml
  label: Argorant Blocklist API
  slug: argorant-com-blocklist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argorant-com/openapi/argorant-com-blocklist-api-openapi.yml
- filename: argorant-com-campaigns-api-openapi.yml
  format: yaml
  label: Argorant Campaigns API
  slug: argorant-com-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argorant-com/openapi/argorant-com-campaigns-api-openapi.yml
- filename: argorant-com-companies-api-openapi.yml
  format: yaml
  label: Argorant Companies API
  slug: argorant-com-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argorant-com/openapi/argorant-com-companies-api-openapi.yml
- filename: argorant-com-credits-api-openapi.yml
  format: yaml
  label: Argorant Credits API
  slug: argorant-com-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argorant-com/openapi/argorant-com-credits-api-openapi.yml
- filename: argorant-com-email-finder-api-openapi.yml
  format: yaml
  label: Argorant Email finder API
  slug: argorant-com-email-finder-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argorant-com/openapi/argorant-com-email-finder-api-openapi.yml
- filename: argorant-com-enrich-api-openapi.yml
  format: yaml
  label: Argorant Enrich API
  slug: argorant-com-enrich-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argorant-com/openapi/argorant-com-enrich-api-openapi.yml
- filename: argorant-com-exports-api-openapi.yml
  format: yaml
  label: Argorant Exports API
  slug: argorant-com-exports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argorant-com/openapi/argorant-com-exports-api-openapi.yml
- filename: argorant-com-inbox-api-openapi.yml
  format: yaml
  label: Argorant Inbox API
  slug: argorant-com-inbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argorant-com/openapi/argorant-com-inbox-api-openapi.yml
- filename: argorant-com-integrations-api-openapi.yml
  format: yaml
  label: Argorant Integrations API
  slug: argorant-com-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argorant-com/openapi/argorant-com-integrations-api-openapi.yml
- filename: argorant-com-lists-api-openapi.yml
  format: yaml
  label: Argorant Lists API
  slug: argorant-com-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argorant-com/openapi/argorant-com-lists-api-openapi.yml
- filename: argorant-com-lookups-api-openapi.yml
  format: yaml
  label: Argorant Lookups API
  slug: argorant-com-lookups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argorant-com/openapi/argorant-com-lookups-api-openapi.yml
- filename: argorant-com-mailboxes-api-openapi.yml
  format: yaml
  label: Argorant Mailboxes API
  slug: argorant-com-mailboxes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argorant-com/openapi/argorant-com-mailboxes-api-openapi.yml
- filename: argorant-com-people-api-openapi.yml
  format: yaml
  label: Argorant People API
  slug: argorant-com-people-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argorant-com/openapi/argorant-com-people-api-openapi.yml
- filename: argorant-com-verification-api-openapi.yml
  format: yaml
  label: Argorant Verification API
  slug: argorant-com-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argorant-com/openapi/argorant-com-verification-api-openapi.yml
- filename: argorant-com-webhooks-api-openapi.yml
  format: yaml
  label: Argorant Webhooks API
  slug: argorant-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argorant-com/openapi/argorant-com-webhooks-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: (d) scrape, crawl, bulk-download, or perform automated extraction from the service other than through the documented REST API, MCP server, and CLI within your plan limits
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
    llms_txt_url: https://argorant.com/llms.txt
    x-probed: https://argorant.com
  train_ai:
    stance: conditional
    text: use the Database or any exported data to build, train, improve, validate, or benchmark any product or service that competes with Argorant, including any contact database, enrichment service, lead-generation dataset, or machine-learning model intended to reproduce Database contents
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Argorant
provenance_date: '2026-11-09'
provider_name: Argorant
provider_slug: argorant-com
slug: argorant-com-ai-preferences
source_date: '2026-11-09'
source_filename: argorant-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://argorant.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Argorant\naid: argorant-com\nurl: https://argorant.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: use the Database or any exported data to build, train, improve, validate, or benchmark any product or service\n    that competes with Argorant, including any contact database, enrichment service, lead-generation dataset, or\n    machine-learning model intended to reproduce Database contents\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text:\
  \ (d) scrape, crawl, bulk-download, or perform automated extraction from the service other than through the\n    documented REST API, MCP server, and CLI within your plan limits\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://argorant.com/llms.txt\n  x-probed: https://argorant.com\n"
source_yaml_url: https://artifacts.apis.io/argorant-com/ai-preferences/argorant-com-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Argorant's own page on 2026-11-09.
synthetic: false
tags:
- B2B
- Data
- Email Verification
- Artificial Intelligence
- Outreach
- Software-as-a-Service
---
