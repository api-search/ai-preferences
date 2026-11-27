---
api_specs:
- filename: usertesting-clip-api-openapi.yml
  format: yaml
  label: UserTesting Clip API
  slug: usertesting-clip-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usertesting/openapi/usertesting-clip-api-openapi.yml
- filename: usertesting-general-session-data-api-openapi.yml
  format: yaml
  label: UserTesting General Session Data API
  slug: usertesting-general-session-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usertesting/openapi/usertesting-general-session-data-api-openapi.yml
- filename: usertesting-highlightreel-api-openapi.yml
  format: yaml
  label: UserTesting Highlightreel API
  slug: usertesting-highlightreel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usertesting/openapi/usertesting-highlightreel-api-openapi.yml
- filename: usertesting-qxscore-data-api-openapi.yml
  format: yaml
  label: UserTesting QXscore Data API
  slug: usertesting-qxscore-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usertesting/openapi/usertesting-qxscore-data-api-openapi.yml
- filename: usertesting-session-api-openapi.yml
  format: yaml
  label: UserTesting Session API
  slug: usertesting-session-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usertesting/openapi/usertesting-session-api-openapi.yml
- filename: usertesting-studies-api-openapi.yml
  format: yaml
  label: UserTesting Studies API
  slug: usertesting-studies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usertesting/openapi/usertesting-studies-api-openapi.yml
- filename: usertesting-video-data-api-openapi.yml
  format: yaml
  label: UserTesting Video Data API
  slug: usertesting-video-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usertesting/openapi/usertesting-video-data-api-openapi.yml
- filename: usertesting-workspaces-api-openapi.yml
  format: yaml
  label: UserTesting Workspaces API
  slug: usertesting-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usertesting/openapi/usertesting-workspaces-api-openapi.yml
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
    x-probed: https://www.usertesting.com
  train_ai:
    stance: prohibited
    text: access or use the Products to train an artificial intelligence or machine learning algorithm.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: UserTesting
provenance_date: '2026-11-10'
provider_name: UserTesting
provider_slug: usertesting
slug: usertesting-ai-preferences
source_date: '2026-11-10'
source_filename: usertesting-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.usertesting.com/privacy-center/terms-archive
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: UserTesting\naid: usertesting\nurl: https://www.usertesting.com/privacy-center/terms-archive\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: access or use the Products to train an artificial intelligence or machine learning algorithm.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed:\
  \ https://www.usertesting.com\n"
source_yaml_url: https://artifacts.apis.io/usertesting/ai-preferences/usertesting-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from UserTesting's own page on 2026-11-10.
synthetic: false
tags:
- Company
- User Research
- Usability Testing
- Human Insight
- Customer Experience
- Surveys
- Video
- Transcripts
- Experience Metrics
---
