---
api_specs:
- filename: govly-awards-api-openapi.yml
  format: yaml
  label: Govly Awards API
  slug: govly-awards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/govly/openapi/govly-awards-api-openapi.yml
- filename: govly-documents-api-openapi.yml
  format: yaml
  label: Govly Documents API
  slug: govly-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/govly/openapi/govly-documents-api-openapi.yml
- filename: govly-follows-api-openapi.yml
  format: yaml
  label: Govly Follows API
  slug: govly-follows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/govly/openapi/govly-follows-api-openapi.yml
- filename: govly-inbox-api-openapi.yml
  format: yaml
  label: Govly Inbox API
  slug: govly-inbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/govly/openapi/govly-inbox-api-openapi.yml
- filename: govly-opportunities-api-openapi.yml
  format: yaml
  label: Govly Opportunities API
  slug: govly-opportunities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/govly/openapi/govly-opportunities-api-openapi.yml
- filename: govly-quote-submissions-api-openapi.yml
  format: yaml
  label: Govly Quote Submissions API
  slug: govly-quote-submissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/govly/openapi/govly-quote-submissions-api-openapi.yml
- filename: govly-saved-searches-api-openapi.yml
  format: yaml
  label: Govly Saved Searches API
  slug: govly-saved-searches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/govly/openapi/govly-saved-searches-api-openapi.yml
- filename: govly-workspace-attachments-api-openapi.yml
  format: yaml
  label: Govly Workspace Attachments API
  slug: govly-workspace-attachments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/govly/openapi/govly-workspace-attachments-api-openapi.yml
- filename: govly-workspace-comments-api-openapi.yml
  format: yaml
  label: Govly Workspace Comments API
  slug: govly-workspace-comments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/govly/openapi/govly-workspace-comments-api-openapi.yml
- filename: govly-workspace-members-api-openapi.yml
  format: yaml
  label: Govly Workspace Members API
  slug: govly-workspace-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/govly/openapi/govly-workspace-members-api-openapi.yml
- filename: govly-workspaces-api-openapi.yml
  format: yaml
  label: Govly Workspaces API
  slug: govly-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/govly/openapi/govly-workspaces-api-openapi.yml
- filename: govly-contacts-api-openapi.yml
  format: yaml
  label: Govly Contacts API
  slug: govly-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/govly/openapi/govly-contacts-api-openapi.yml
- filename: govly-organization-labels-api-openapi.yml
  format: yaml
  label: Govly Organization Labels API
  slug: govly-organization-labels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/govly/openapi/govly-organization-labels-api-openapi.yml
- filename: govly-organization-users-api-openapi.yml
  format: yaml
  label: Govly Organization Users API
  slug: govly-organization-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/govly/openapi/govly-organization-users-api-openapi.yml
- filename: govly-places-api-openapi.yml
  format: yaml
  label: Govly Places API
  slug: govly-places-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/govly/openapi/govly-places-api-openapi.yml
- filename: govly-product-catalogs-api-openapi.yml
  format: yaml
  label: Govly Product Catalogs API
  slug: govly-product-catalogs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/govly/openapi/govly-product-catalogs-api-openapi.yml
- filename: govly-shares-api-openapi.yml
  format: yaml
  label: Govly Shares API
  slug: govly-shares-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/govly/openapi/govly-shares-api-openapi.yml
- filename: govly-signals-api-openapi.yml
  format: yaml
  label: Govly Signals API
  slug: govly-signals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/govly/openapi/govly-signals-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: use or launch any automated system, including without limitation, "robots," "spiders," or "offline readers," that accesses the Govly Service in a manner that sends more request messages to Govly’s servers in a given period of time than a human can reasonably produce
  agent_onboarding:
    stance: prohibited
    text: request, collect, solicit, or otherwise obtain access to or open a Govly account by automated means or under false or fraudulent pretenses
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: through APIs, MCP clients, AI assistants, connected applications, service accounts, and other integrations that Govly makes available or authorizes, provided that your use complies with these Terms
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.govly.com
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
name: Govly
provenance_date: '2026-11-09'
provider_name: Govly
provider_slug: govly
slug: govly-ai-preferences
source_date: '2026-11-09'
source_filename: govly-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.govly.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Govly\naid: govly\nurl: https://www.govly.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: through APIs, MCP clients, AI assistants, connected applications, service accounts, and other integrations\n    that Govly makes available or authorizes, provided that your use complies with these Terms\nagent_onboarding:\n  stance: prohibited\n  text: request, collect, solicit, or otherwise obtain access to or open a Govly account by automated means or under\n    false or fraudulent pretenses\nagent_actions:\n\
  \  stance: conditional\n  text: use or launch any automated system, including without limitation, \"robots,\" \"spiders,\" or \"offline readers,\"\n    that accesses the Govly Service in a manner that sends more request messages to Govly’s servers in a given period\n    of time than a human can reasonably produce\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.govly.com\n"
source_yaml_url: https://artifacts.apis.io/govly/ai-preferences/govly-ai-preferences.yml
stated_fields:
- ai_use
- agent_onboarding
- agent_actions
summary_line: 3 quoted statements, read from Govly's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Government
- Public Sector
- Procurement
- Government Contracting
- GovTech
- Market Intelligence
- Awards
- Opportunities
- Agents
---
