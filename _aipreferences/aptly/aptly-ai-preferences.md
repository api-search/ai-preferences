---
api_specs:
- filename: aptly-app-api-openapi.yml
  format: yaml
  label: Aptly App API
  slug: aptly-app-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aptly/openapi/aptly-app-api-openapi.yml
- filename: aptly-board-api-openapi.yml
  format: yaml
  label: Aptly Board API
  slug: aptly-board-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aptly/openapi/aptly-board-api-openapi.yml
- filename: aptly-boards-api-openapi.yml
  format: yaml
  label: Aptly Boards API
  slug: aptly-boards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aptly/openapi/aptly-boards-api-openapi.yml
- filename: aptly-cards-api-openapi.yml
  format: yaml
  label: Aptly Cards API
  slug: aptly-cards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aptly/openapi/aptly-cards-api-openapi.yml
- filename: aptly-company-api-openapi.yml
  format: yaml
  label: Aptly Company API
  slug: aptly-company-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aptly/openapi/aptly-company-api-openapi.yml
- filename: aptly-contacts-api-openapi.yml
  format: yaml
  label: Aptly Contacts API
  slug: aptly-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aptly/openapi/aptly-contacts-api-openapi.yml
- filename: aptly-email-api-openapi.yml
  format: yaml
  label: Aptly Email API
  slug: aptly-email-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aptly/openapi/aptly-email-api-openapi.yml
- filename: aptly-files-api-openapi.yml
  format: yaml
  label: Aptly Files API
  slug: aptly-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aptly/openapi/aptly-files-api-openapi.yml
- filename: aptly-inboxes-api-openapi.yml
  format: yaml
  label: Aptly Inboxes API
  slug: aptly-inboxes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aptly/openapi/aptly-inboxes-api-openapi.yml
- filename: aptly-knowledge-api-openapi.yml
  format: yaml
  label: Aptly Knowledge API
  slug: aptly-knowledge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aptly/openapi/aptly-knowledge-api-openapi.yml
- filename: aptly-routinggroups-api-openapi.yml
  format: yaml
  label: Aptly RoutingGroups API
  slug: aptly-routinggroups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aptly/openapi/aptly-routinggroups-api-openapi.yml
- filename: aptly-schema-api-openapi.yml
  format: yaml
  label: Aptly Schema API
  slug: aptly-schema-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aptly/openapi/aptly-schema-api-openapi.yml
- filename: aptly-tasks-api-openapi.yml
  format: yaml
  label: Aptly Tasks API
  slug: aptly-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aptly/openapi/aptly-tasks-api-openapi.yml
- filename: aptly-templates-api-openapi.yml
  format: yaml
  label: Aptly Templates API
  slug: aptly-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aptly/openapi/aptly-templates-api-openapi.yml
- filename: aptly-users-api-openapi.yml
  format: yaml
  label: Aptly Users API
  slug: aptly-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aptly/openapi/aptly-users-api-openapi.yml
- filename: aptly-docs-api-openapi.yml
  format: yaml
  label: Aptly Docs API
  slug: aptly-docs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aptly/openapi/aptly-docs-api-openapi.yml
- filename: aptly-tours-api-openapi.yml
  format: yaml
  label: Aptly Tours API
  slug: aptly-tours-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aptly/openapi/aptly-tours-api-openapi.yml
- filename: aptly-webforms-api-openapi.yml
  format: yaml
  label: Aptly Web Forms API
  slug: aptly-webforms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aptly/openapi/aptly-webforms-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Engage in unauthorized spidering, scraping or harvesting of content or personal information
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
    llms_txt_url: https://www.getaptly.com/llms.txt
    x-probed: https://www.getaptly.com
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
name: Aptly
provenance_date: '2026-11-09'
provider_name: Aptly
provider_slug: aptly
slug: aptly-ai-preferences
source_date: '2026-11-09'
source_filename: aptly-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.getaptly.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Aptly\naid: aptly\nurl: https://www.getaptly.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Engage in unauthorized spidering, scraping or harvesting of content or personal information\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.getaptly.com/llms.txt\n  x-probed: https://www.getaptly.com\n"
source_yaml_url: https://artifacts.apis.io/aptly/ai-preferences/aptly-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Aptly's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Cloud Saas
- Property Management
- Real Estate
- PropTech
- CRM
- Workflow Automation
- AI Agents
- Communications
- MCP
---
