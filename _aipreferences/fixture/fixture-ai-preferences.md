---
api_specs:
- filename: fixture-accounts-api-openapi.yml
  format: yaml
  label: Fixture Accounts API
  slug: fixture-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fixture/openapi/fixture-accounts-api-openapi.yml
- filename: fixture-activities-api-openapi.yml
  format: yaml
  label: Fixture Activities API
  slug: fixture-activities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fixture/openapi/fixture-activities-api-openapi.yml
- filename: fixture-contacts-api-openapi.yml
  format: yaml
  label: Fixture Contacts API
  slug: fixture-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fixture/openapi/fixture-contacts-api-openapi.yml
- filename: fixture-deals-api-openapi.yml
  format: yaml
  label: Fixture Deals API
  slug: fixture-deals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fixture/openapi/fixture-deals-api-openapi.yml
- filename: fixture-fixture-api-api-openapi.yml
  format: yaml
  label: Fixture API
  slug: fixture-fixture-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fixture/openapi/fixture-fixture-api-api-openapi.yml
- filename: fixture-leads-api-openapi.yml
  format: yaml
  label: Fixture Leads API
  slug: fixture-leads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fixture/openapi/fixture-leads-api-openapi.yml
- filename: fixture-notes-api-openapi.yml
  format: yaml
  label: Fixture Notes API
  slug: fixture-notes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fixture/openapi/fixture-notes-api-openapi.yml
- filename: fixture-pipelines-api-openapi.yml
  format: yaml
  label: Fixture Pipelines API
  slug: fixture-pipelines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fixture/openapi/fixture-pipelines-api-openapi.yml
- filename: fixture-task-statuses-api-openapi.yml
  format: yaml
  label: Fixture Task Statuses API
  slug: fixture-task-statuses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fixture/openapi/fixture-task-statuses-api-openapi.yml
- filename: fixture-tasks-api-openapi.yml
  format: yaml
  label: Fixture Tasks API
  slug: fixture-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fixture/openapi/fixture-tasks-api-openapi.yml
- filename: fixture-users-api-openapi.yml
  format: yaml
  label: Fixture Users API
  slug: fixture-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fixture/openapi/fixture-users-api-openapi.yml
- filename: fixture-custom-fields-api-openapi.yml
  format: yaml
  label: Fixture Custom Fields API
  slug: fixture-custom-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fixture/openapi/fixture-custom-fields-api-openapi.yml
- filename: fixture-lead-lists-api-openapi.yml
  format: yaml
  label: Fixture Lead Lists API
  slug: fixture-lead-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fixture/openapi/fixture-lead-lists-api-openapi.yml
- filename: fixture-reporting-api-openapi.yml
  format: yaml
  label: Fixture Reporting API
  slug: fixture-reporting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fixture/openapi/fixture-reporting-api-openapi.yml
- filename: fixture-event-subscriptions-api-openapi.yml
  format: yaml
  label: Fixture Event Subscriptions API
  slug: fixture-event-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fixture/openapi/fixture-event-subscriptions-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: unstated
    text: null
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
    x-probed: https://fixture.app
  train_ai:
    stance: conditional
    text: Fixture does not use Customer Data to train general-purpose machine learning models.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Fixture
provenance_date: '2026-11-09'
provider_name: Fixture
provider_slug: fixture
slug: fixture-ai-preferences
source_date: '2026-11-09'
source_filename: fixture-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.fixture.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Fixture\naid: fixture\nurl: https://www.fixture.ai/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: Fixture does not use Customer Data to train general-purpose machine learning models.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://fixture.app\n"
source_yaml_url: https://artifacts.apis.io/fixture/ai-preferences/fixture-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from Fixture's own page on 2026-11-09.
synthetic: false
tags:
- Company
- CRM
- Sales
- B2B
- Artificial Intelligence
- Agents
- MCP
---
