---
api_specs:
- filename: rocketlane-comments-api-openapi.yml
  format: yaml
  label: Rocketlane Comments API
  slug: rocketlane-comments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rocketlane/openapi/rocketlane-comments-api-openapi.yml
- filename: rocketlane-conversations-api-openapi.yml
  format: yaml
  label: Rocketlane Conversations API
  slug: rocketlane-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rocketlane/openapi/rocketlane-conversations-api-openapi.yml
- filename: rocketlane-fields-api-openapi.yml
  format: yaml
  label: Rocketlane Fields API
  slug: rocketlane-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rocketlane/openapi/rocketlane-fields-api-openapi.yml
- filename: rocketlane-invoices-api-openapi.yml
  format: yaml
  label: Rocketlane Invoices API
  slug: rocketlane-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rocketlane/openapi/rocketlane-invoices-api-openapi.yml
- filename: rocketlane-phases-api-openapi.yml
  format: yaml
  label: Rocketlane Phases API
  slug: rocketlane-phases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rocketlane/openapi/rocketlane-phases-api-openapi.yml
- filename: rocketlane-projects-api-openapi.yml
  format: yaml
  label: Rocketlane Projects API
  slug: rocketlane-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rocketlane/openapi/rocketlane-projects-api-openapi.yml
- filename: rocketlane-resource-allocations-api-openapi.yml
  format: yaml
  label: Rocketlane Resource Allocations API
  slug: rocketlane-resource-allocations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rocketlane/openapi/rocketlane-resource-allocations-api-openapi.yml
- filename: rocketlane-space-documents-api-openapi.yml
  format: yaml
  label: Rocketlane Space Documents API
  slug: rocketlane-space-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rocketlane/openapi/rocketlane-space-documents-api-openapi.yml
- filename: rocketlane-spaces-api-openapi.yml
  format: yaml
  label: Rocketlane Spaces API
  slug: rocketlane-spaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rocketlane/openapi/rocketlane-spaces-api-openapi.yml
- filename: rocketlane-tasks-api-openapi.yml
  format: yaml
  label: Rocketlane Tasks API
  slug: rocketlane-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rocketlane/openapi/rocketlane-tasks-api-openapi.yml
- filename: rocketlane-time-offs-api-openapi.yml
  format: yaml
  label: Rocketlane Time-Offs API
  slug: rocketlane-time-offs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rocketlane/openapi/rocketlane-time-offs-api-openapi.yml
- filename: rocketlane-time-tracking-api-openapi.yml
  format: yaml
  label: Rocketlane Time Tracking API
  slug: rocketlane-time-tracking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rocketlane/openapi/rocketlane-time-tracking-api-openapi.yml
- filename: rocketlane-users-api-openapi.yml
  format: yaml
  label: Rocketlane Users API
  slug: rocketlane-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rocketlane/openapi/rocketlane-users-api-openapi.yml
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
    stance: conditional
    text: use or access any Rocketlane’s features or functionalities that utilizes artificial intelligence or machine learning models (i) to train or develop artificial intelligence, machine learning models or related AI technology
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.rocketlane.com/llms.txt
    x-probed: https://rocketlane.com
  train_ai:
    stance: prohibited
    text: Rocketlane shall not use the Customer Data to train its artificial intelligence or machine learning models.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Rocketlane
provenance_date: '2026-11-10'
provider_name: Rocketlane
provider_slug: rocketlane
slug: rocketlane-ai-preferences
source_date: '2026-11-10'
source_filename: rocketlane-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.rocketlane.com/legal/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Rocketlane\naid: rocketlane\nurl: https://www.rocketlane.com/legal/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Rocketlane shall not use the Customer Data to train its artificial intelligence or machine learning models.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: use or access any Rocketlane’s features or functionalities that utilizes artificial intelligence or machine\n    learning models (i) to train or develop artificial intelligence, machine learning models or related AI technology\nagent_onboarding:\n  stance: unstated\n  text:\
  \ null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.rocketlane.com/llms.txt\n  x-probed: https://rocketlane.com\n"
source_yaml_url: https://artifacts.apis.io/rocketlane/ai-preferences/rocketlane-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
summary_line: 2 quoted statements, read from Rocketlane's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Professional Services Automation
- Project Management
- Customer Onboarding
- Resource Management
- Time Tracking
- PSA
- Software-as-a-Service
---
