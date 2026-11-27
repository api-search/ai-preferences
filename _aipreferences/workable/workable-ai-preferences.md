---
api_specs:
- filename: workable-accounts-api-openapi.yml
  format: yaml
  label: Workable Accounts API
  slug: workable-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workable/openapi/workable-accounts-api-openapi.yml
- filename: workable-candidates-api-openapi.yml
  format: yaml
  label: Workable Candidates API
  slug: workable-candidates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workable/openapi/workable-candidates-api-openapi.yml
- filename: workable-departments-api-openapi.yml
  format: yaml
  label: Workable Departments API
  slug: workable-departments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workable/openapi/workable-departments-api-openapi.yml
- filename: workable-employees-api-openapi.yml
  format: yaml
  label: Workable Employees API
  slug: workable-employees-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workable/openapi/workable-employees-api-openapi.yml
- filename: workable-events-api-openapi.yml
  format: yaml
  label: Workable Events API
  slug: workable-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workable/openapi/workable-events-api-openapi.yml
- filename: workable-jobs-api-openapi.yml
  format: yaml
  label: Workable Jobs API
  slug: workable-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workable/openapi/workable-jobs-api-openapi.yml
- filename: workable-members-api-openapi.yml
  format: yaml
  label: Workable Members API
  slug: workable-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workable/openapi/workable-members-api-openapi.yml
- filename: workable-offers-api-openapi.yml
  format: yaml
  label: Workable Offers API
  slug: workable-offers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workable/openapi/workable-offers-api-openapi.yml
- filename: workable-recruiters-api-openapi.yml
  format: yaml
  label: Workable Recruiters API
  slug: workable-recruiters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workable/openapi/workable-recruiters-api-openapi.yml
- filename: workable-requisitions-api-openapi.yml
  format: yaml
  label: Workable Requisitions API
  slug: workable-requisitions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workable/openapi/workable-requisitions-api-openapi.yml
- filename: workable-stages-api-openapi.yml
  format: yaml
  label: Workable Stages API
  slug: workable-stages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workable/openapi/workable-stages-api-openapi.yml
- filename: workable-subscriptions-api-openapi.yml
  format: yaml
  label: Workable Subscriptions API
  slug: workable-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workable/openapi/workable-subscriptions-api-openapi.yml
- filename: workable-custom-attributes-api-openapi.yml
  format: yaml
  label: Workable Custom Attributes API
  slug: workable-custom-attributes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workable/openapi/workable-custom-attributes-api-openapi.yml
- filename: workable-review-cycles-api-openapi.yml
  format: yaml
  label: Workable Review Cycles API
  slug: workable-review-cycles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workable/openapi/workable-review-cycles-api-openapi.yml
- filename: workable-time-off-api-openapi.yml
  format: yaml
  label: Workable Time Off API
  slug: workable-time-off-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workable/openapi/workable-time-off-api-openapi.yml
- filename: workable-time-tracking-api-openapi.yml
  format: yaml
  label: Workable Time Tracking API
  slug: workable-time-tracking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workable/openapi/workable-time-tracking-api-openapi.yml
claim_count: 2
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
    stance: allowed
    text: The AI-powered Features are optional and provided on an “as is” basis.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: https://www.workable.com/llms.txt
    x-probed: https://www.workable.com
  train_ai:
    stance: prohibited
    text: Customer shall refrain from using the AI-powered Features or any Inputs or Outputs to develop, train or improve any AI models that compete with Workable's AI-powered Features.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Workable
provenance_date: '2026-11-10'
provider_name: Workable
provider_slug: workable
slug: workable-ai-preferences
source_date: '2026-11-10'
source_filename: workable-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.workable.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Workable\naid: workable\nurl: https://www.workable.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Customer shall refrain from using the AI-powered Features or any Inputs or Outputs to develop, train or\n    improve any AI models that compete with Workable's AI-powered Features.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: The AI-powered Features are optional and provided on an “as is” basis.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text:\
  \ null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://www.workable.com/llms.txt\n  x-probed: https://www.workable.com\n"
source_yaml_url: https://artifacts.apis.io/workable/ai-preferences/workable-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
summary_line: 2 quoted statements, read from Workable's own page on 2026-11-10.
synthetic: false
tags:
- Human Resources
- Applicant Tracking
- Recruiting
- Sourcing
- Video Interviews
- Assessment
- Software-as-a-Service
---
