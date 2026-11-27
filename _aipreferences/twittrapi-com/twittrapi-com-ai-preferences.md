---
api_specs:
- filename: twittrapi-com-account-actions-api-openapi.yml
  format: yaml
  label: twittrapi-com Account actions API
  slug: twittrapi-com-account-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/twittrapi-com/openapi/twittrapi-com-account-actions-api-openapi.yml
- filename: twittrapi-com-account-api-openapi.yml
  format: yaml
  label: twittrapi-com Account API
  slug: twittrapi-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/twittrapi-com/openapi/twittrapi-com-account-api-openapi.yml
- filename: twittrapi-com-communities-api-openapi.yml
  format: yaml
  label: twittrapi-com Communities API
  slug: twittrapi-com-communities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/twittrapi-com/openapi/twittrapi-com-communities-api-openapi.yml
- filename: twittrapi-com-jobs-api-openapi.yml
  format: yaml
  label: twittrapi-com Jobs API
  slug: twittrapi-com-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/twittrapi-com/openapi/twittrapi-com-jobs-api-openapi.yml
- filename: twittrapi-com-lists-api-openapi.yml
  format: yaml
  label: twittrapi-com Lists API
  slug: twittrapi-com-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/twittrapi-com/openapi/twittrapi-com-lists-api-openapi.yml
- filename: twittrapi-com-misc-api-openapi.yml
  format: yaml
  label: twittrapi-com Misc API
  slug: twittrapi-com-misc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/twittrapi-com/openapi/twittrapi-com-misc-api-openapi.yml
- filename: twittrapi-com-search-api-openapi.yml
  format: yaml
  label: twittrapi-com Search API
  slug: twittrapi-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/twittrapi-com/openapi/twittrapi-com-search-api-openapi.yml
- filename: twittrapi-com-trends-api-openapi.yml
  format: yaml
  label: twittrapi-com Trends API
  slug: twittrapi-com-trends-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/twittrapi-com/openapi/twittrapi-com-trends-api-openapi.yml
- filename: twittrapi-com-tweets-api-openapi.yml
  format: yaml
  label: twittrapi-com Tweets API
  slug: twittrapi-com-tweets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/twittrapi-com/openapi/twittrapi-com-tweets-api-openapi.yml
- filename: twittrapi-com-users-api-openapi.yml
  format: yaml
  label: twittrapi-com Users API
  slug: twittrapi-com-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/twittrapi-com/openapi/twittrapi-com-users-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Account actions (posting, liking, following, direct messages and similar) act on the X account whose session you send with the request, and only on that account.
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
    llms_txt_url: https://www.twittrapi.com/llms.txt
    x-probed: https://twittrapi.com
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
name: twittrapi-com
provenance_date: '2026-11-10'
provider_name: twittrapi-com
provider_slug: twittrapi-com
slug: twittrapi-com-ai-preferences
source_date: '2026-11-10'
source_filename: twittrapi-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.twittrapi.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: twittrapi-com\naid: twittrapi-com\nurl: https://www.twittrapi.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Account actions (posting, liking, following, direct messages and similar) act on the X account whose session\n    you send with the request, and only on that account.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n\
  \  ai_txt_url: null\n  llms_txt_url: https://www.twittrapi.com/llms.txt\n  x-probed: https://twittrapi.com\n"
source_yaml_url: https://artifacts.apis.io/twittrapi-com/ai-preferences/twittrapi-com-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from twittrapi-com's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Twitter
- X
- Data API
- MCP
---
