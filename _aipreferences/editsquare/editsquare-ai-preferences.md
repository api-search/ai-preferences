---
api_specs:
- filename: editsquare-projects-api-openapi.yml
  format: yaml
  label: Edit Square Projects API
  slug: editsquare-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/editsquare/openapi/editsquare-projects-api-openapi.yml
- filename: editsquare-renders-api-openapi.yml
  format: yaml
  label: Edit Square Renders API
  slug: editsquare-renders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/editsquare/openapi/editsquare-renders-api-openapi.yml
- filename: editsquare-teams-api-openapi.yml
  format: yaml
  label: Edit Square Teams API
  slug: editsquare-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/editsquare/openapi/editsquare-teams-api-openapi.yml
- filename: editsquare-templates-api-openapi.yml
  format: yaml
  label: Edit Square Templates API
  slug: editsquare-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/editsquare/openapi/editsquare-templates-api-openapi.yml
- filename: editsquare-users-api-openapi.yml
  format: yaml
  label: Edit Square Users API
  slug: editsquare-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/editsquare/openapi/editsquare-users-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: scrape, crawl or bulk-download the Services or the Edit Square Materials, or use them to build a competing product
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
    aipref_header: null
    content_signals: null
    llms_txt_url: null
    x-probed: https://editsquare.com
  train_ai:
    stance: prohibited
    text: We will not use your Content or Outputs to train AI models.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Edit Square
provenance_date: '2026-11-09'
provider_name: Edit Square
provider_slug: editsquare
slug: editsquare-ai-preferences
source_date: '2026-11-09'
source_filename: editsquare-ai-preferences.yml
source_heading: AI Preferences
source_page: https://editsquare.com/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Edit Square\naid: editsquare\nurl: https://editsquare.com/terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We will not use your Content or Outputs to train AI models.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: scrape, crawl or bulk-download the Services or the Edit Square Materials, or use them to build a competing\n    product\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: null\n  content_signals: null\n\
  \  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://editsquare.com\n"
source_yaml_url: https://artifacts.apis.io/editsquare/ai-preferences/editsquare-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Edit Square's own page on 2026-11-09.
synthetic: false
tags:
- Motion Graphics
- Video Editing
- Cloud Rendering
---
