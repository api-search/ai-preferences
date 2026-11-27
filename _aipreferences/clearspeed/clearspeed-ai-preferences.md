---
api_specs:
- filename: clearspeed-clearspeed-integration-api-api-openapi.yml
  format: yaml
  label: Clearspeed Clearspeed Integration API
  slug: clearspeed-clearspeed-integration-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clearspeed/openapi/clearspeed-clearspeed-integration-api-api-openapi.yml
- filename: clearspeed-participant-api-openapi.yml
  format: yaml
  label: Clearspeed Participant API
  slug: clearspeed-participant-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clearspeed/openapi/clearspeed-participant-api-openapi.yml
- filename: clearspeed-tenants-api-openapi.yml
  format: yaml
  label: Clearspeed Tenants API
  slug: clearspeed-tenants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clearspeed/openapi/clearspeed-tenants-api-openapi.yml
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
    llms_txt_url: https://www.clearspeed.com/llms.txt
    x-probed: https://www.clearspeed.com
  train_ai:
    stance: prohibited
    text: use the Call Data and/or Call Results to train any artificial intelligence models
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Clearspeed
provenance_date: '2026-11-09'
provider_name: Clearspeed
provider_slug: clearspeed
slug: clearspeed-ai-preferences
source_date: '2026-11-09'
source_filename: clearspeed-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.clearspeed.com/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Clearspeed\naid: clearspeed\nurl: https://www.clearspeed.com/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: prohibited\n  text: use the Call Data and/or Call Results to train any artificial intelligence models\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.clearspeed.com/llms.txt\n\
  \  x-probed: https://www.clearspeed.com\n"
source_yaml_url: https://artifacts.apis.io/clearspeed/ai-preferences/clearspeed-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from Clearspeed's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Risk Assessment
- Fraud Prevention
- Voice Analytics
- Artificial Intelligence
- Insurance
- Identity Verification
- Screening
- Security
---
