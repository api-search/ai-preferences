---
api_specs:
- filename: google-cloud-app-engine-apps-api-openapi.yml
  format: yaml
  label: Google Cloud App Engine Apps API
  slug: google-cloud-app-engine-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-cloud-app-engine/openapi/google-cloud-app-engine-apps-api-openapi.yml
- filename: google-cloud-app-engine-projects-api-openapi.yml
  format: yaml
  label: Google Cloud App Engine Projects API
  slug: google-cloud-app-engine-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-cloud-app-engine/openapi/google-cloud-app-engine-projects-api-openapi.yml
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
    x-probed: https://www.google.com
  train_ai:
    stance: prohibited
    text: will not access, use, or process Customer Data for any other purpose.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Google Cloud App Engine
provenance_date: '2026-11-09'
provider_name: Google Cloud App Engine
provider_slug: google-cloud-app-engine
slug: google-cloud-app-engine-ai-preferences
source_date: '2026-11-09'
source_filename: google-cloud-app-engine-ai-preferences.yml
source_heading: AI Preferences
source_page: https://cloud.google.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Google Cloud App Engine\naid: google-cloud-app-engine\nurl: https://cloud.google.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: prohibited\n  text: will not access, use, or process Customer Data for any other purpose.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.google.com\n"
source_yaml_url: https://artifacts.apis.io/google-cloud-app-engine/ai-preferences/google-cloud-app-engine-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from Google Cloud App Engine's own page on 2026-11-09.
synthetic: false
tags:
- App Engine
- Compute
- Google Cloud
- Platform-as-a-Service
- Serverless
- Web Applications
---
