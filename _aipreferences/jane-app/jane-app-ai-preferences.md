---
api_specs:
- filename: jane-app-appointments-api-openapi.yml
  format: yaml
  label: Jane Appointments API
  slug: jane-app-appointments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jane-app/openapi/jane-app-appointments-api-openapi.yml
- filename: jane-app-catalog-api-openapi.yml
  format: yaml
  label: Jane Catalog API
  slug: jane-app-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jane-app/openapi/jane-app-catalog-api-openapi.yml
- filename: jane-app-company-api-openapi.yml
  format: yaml
  label: Jane Company API
  slug: jane-app-company-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jane-app/openapi/jane-app-company-api-openapi.yml
- filename: jane-app-disciplines-api-openapi.yml
  format: yaml
  label: Jane Disciplines API
  slug: jane-app-disciplines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jane-app/openapi/jane-app-disciplines-api-openapi.yml
- filename: jane-app-documentuploads-api-openapi.yml
  format: yaml
  label: Jane Document Uploads API
  slug: jane-app-documentuploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jane-app/openapi/jane-app-documentuploads-api-openapi.yml
- filename: jane-app-extensions-api-openapi.yml
  format: yaml
  label: Jane Extensions API
  slug: jane-app-extensions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jane-app/openapi/jane-app-extensions-api-openapi.yml
- filename: jane-app-locations-api-openapi.yml
  format: yaml
  label: Jane Locations API
  slug: jane-app-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jane-app/openapi/jane-app-locations-api-openapi.yml
- filename: jane-app-medications-api-openapi.yml
  format: yaml
  label: Jane Medications API
  slug: jane-app-medications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jane-app/openapi/jane-app-medications-api-openapi.yml
- filename: jane-app-observations-api-openapi.yml
  format: yaml
  label: Jane Observations API
  slug: jane-app-observations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jane-app/openapi/jane-app-observations-api-openapi.yml
- filename: jane-app-patients-api-openapi.yml
  format: yaml
  label: Jane Patients API
  slug: jane-app-patients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jane-app/openapi/jane-app-patients-api-openapi.yml
- filename: jane-app-treatments-api-openapi.yml
  format: yaml
  label: Jane Treatments API
  slug: jane-app-treatments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jane-app/openapi/jane-app-treatments-api-openapi.yml
- filename: jane-app-webhooks-api-openapi.yml
  format: yaml
  label: Jane Webhooks API
  slug: jane-app-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jane-app/openapi/jane-app-webhooks-api-openapi.yml
- filename: jane-app-care-plans-api-openapi.yml
  format: yaml
  label: Jane Care Plans API
  slug: jane-app-care-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jane-app/openapi/jane-app-care-plans-api-openapi.yml
- filename: jane-app-staff-members-api-openapi.yml
  format: yaml
  label: Jane Staff Members API
  slug: jane-app-staff-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jane-app/openapi/jane-app-staff-members-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: harvest, scrape or otherwise collect (including through use of any robot, spider, crawler, program, or other technology or device) information about others from our Services, including names and email addresses, without Jane’s prior written consent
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
    content_signals: true
    llms_txt_url: null
    x-probed: https://jane.app
  train_ai:
    stance: prohibited
    text: or train any artificial intelligence or machine learning model, product, or service, or to benchmark the Services for a competitor
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Jane
provenance_date: '2026-11-09'
provider_name: Jane
provider_slug: jane-app
slug: jane-app-ai-preferences
source_date: '2026-11-09'
source_filename: jane-app-ai-preferences.yml
source_heading: AI Preferences
source_page: https://jane.app/legal/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Jane\naid: jane-app\nurl: https://jane.app/legal/terms-of-use\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: or train any artificial intelligence or machine learning model, product, or service, or to benchmark the\n    Services for a competitor\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: harvest, scrape or otherwise collect (including through use of any robot, spider, crawler, program, or other\n    technology or device) information about others\
  \ from our Services, including names and email addresses, without\n    Jane’s prior written consent\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://jane.app\n"
source_yaml_url: https://artifacts.apis.io/jane-app/ai-preferences/jane-app-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Jane's own page on 2026-11-09.
synthetic: false
tags:
- Healthcare
- Canada
- Practice Management
- Electronic Health Records
- Scheduling
- Clinical Documentation
- Telehealth
- Health and Wellness
- REST API
- OAuth
- Webhook
- Authentication
---
