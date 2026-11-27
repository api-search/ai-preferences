---
api_specs:
- filename: spycloud-breach-api-openapi.yml
  format: yaml
  label: SpyCloud Breach API
  slug: spycloud-breach-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spycloud/openapi/spycloud-breach-api-openapi.yml
- filename: spycloud-check-api-openapi.yml
  format: yaml
  label: SpyCloud Check API
  slug: spycloud-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spycloud/openapi/spycloud-check-api-openapi.yml
- filename: spycloud-compass-api-openapi.yml
  format: yaml
  label: SpyCloud Compass API
  slug: spycloud-compass-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spycloud/openapi/spycloud-compass-api-openapi.yml
- filename: spycloud-data-api-openapi.yml
  format: yaml
  label: SpyCloud Data API
  slug: spycloud-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spycloud/openapi/spycloud-data-api-openapi.yml
- filename: spycloud-query-api-openapi.yml
  format: yaml
  label: SpyCloud Query API
  slug: spycloud-query-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spycloud/openapi/spycloud-query-api-openapi.yml
- filename: spycloud-stats-api-openapi.yml
  format: yaml
  label: SpyCloud Stats API
  slug: spycloud-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spycloud/openapi/spycloud-stats-api-openapi.yml
- filename: spycloud-watchlist-api-openapi.yml
  format: yaml
  label: SpyCloud Watchlist API
  slug: spycloud-watchlist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spycloud/openapi/spycloud-watchlist-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use any robot, spider, or other automatic device, process, or means to access the Website for any purpose, including monitoring or copying any of the material on the Website;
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
    llms_txt_url: https://spycloud.com/llms.txt
    x-probed: https://spycloud.com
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
name: SpyCloud
provenance_date: '2026-11-10'
provider_name: SpyCloud
provider_slug: spycloud
slug: spycloud-ai-preferences
source_date: '2026-11-10'
source_filename: spycloud-ai-preferences.yml
source_heading: AI Preferences
source_page: https://spycloud.com/legal/terms-of-use/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: SpyCloud\naid: spycloud\nurl: https://spycloud.com/legal/terms-of-use/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use any robot, spider, or other automatic device, process, or means to access the Website for any purpose,\n    including monitoring or copying any of the material on the Website;\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals:\
  \ false\n  ai_txt_url: null\n  llms_txt_url: https://spycloud.com/llms.txt\n  x-probed: https://spycloud.com\n"
source_yaml_url: https://artifacts.apis.io/spycloud/ai-preferences/spycloud-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from SpyCloud's own page on 2026-11-10.
synthetic: false
tags:
- Cybersecurity
- Threat Intelligence
- Identity
- Fraud Prevention
- Account Takeover
- Dark Web
- Breach Data
- Malware
- Authentication
- Security
---
