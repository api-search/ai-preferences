---
api_specs:
- filename: sprig-purge-api-openapi.yml
  format: yaml
  label: Sprig Purge API
  slug: sprig-purge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sprig/openapi/sprig-purge-api-openapi.yml
- filename: sprig-responses-api-openapi.yml
  format: yaml
  label: Sprig Responses API
  slug: sprig-responses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sprig/openapi/sprig-responses-api-openapi.yml
- filename: sprig-surveys-api-openapi.yml
  format: yaml
  label: Sprig Surveys API
  slug: sprig-surveys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sprig/openapi/sprig-surveys-api-openapi.yml
- filename: sprig-themes-api-openapi.yml
  format: yaml
  label: Sprig Themes API
  slug: sprig-themes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sprig/openapi/sprig-themes-api-openapi.yml
- filename: sprig-users-api-openapi.yml
  format: yaml
  label: Sprig Users API
  slug: sprig-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sprig/openapi/sprig-users-api-openapi.yml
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
    x-probed: https://sprig.com
  train_ai:
    stance: prohibited
    text: Sprig will access and use Company Data solely to provide and maintain the Services and Support under this Agreement
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Sprig
provenance_date: '2026-11-10'
provider_name: Sprig
provider_slug: sprig
slug: sprig-ai-preferences
source_date: '2026-11-10'
source_filename: sprig-ai-preferences.yml
source_heading: AI Preferences
source_page: https://sprig.com/ssa
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Sprig\naid: sprig\nurl: https://sprig.com/ssa\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Sprig will access and use Company Data solely to provide and maintain the Services and Support under this\n    Agreement\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://sprig.com\n"
source_yaml_url: https://artifacts.apis.io/sprig/ai-preferences/sprig-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from Sprig's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Product Research
- Surveys
- User Insights
- Customer Experience
- Analytics
- Product Analytics
- Artificial Intelligence
- Software-as-a-Service
---
