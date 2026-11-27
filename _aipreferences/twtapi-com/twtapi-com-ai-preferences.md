---
api_specs:
- filename: twtapi-com-admin-api-openapi.yml
  format: yaml
  label: twtapi-com Admin API
  slug: twtapi-com-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/twtapi-com/openapi/twtapi-com-admin-api-openapi.yml
- filename: twtapi-com-agent-api-openapi.yml
  format: yaml
  label: twtapi-com Agent API
  slug: twtapi-com-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/twtapi-com/openapi/twtapi-com-agent-api-openapi.yml
- filename: twtapi-com-auth-api-openapi.yml
  format: yaml
  label: twtapi-com Auth API
  slug: twtapi-com-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/twtapi-com/openapi/twtapi-com-auth-api-openapi.yml
- filename: twtapi-com-captcha-api-openapi.yml
  format: yaml
  label: twtapi-com Captcha API
  slug: twtapi-com-captcha-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/twtapi-com/openapi/twtapi-com-captcha-api-openapi.yml
- filename: twtapi-com-myapi-api-openapi.yml
  format: yaml
  label: twtapi-com Myapi API
  slug: twtapi-com-myapi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/twtapi-com/openapi/twtapi-com-myapi-api-openapi.yml
- filename: twtapi-com-payment-api-openapi.yml
  format: yaml
  label: twtapi-com Payment API
  slug: twtapi-com-payment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/twtapi-com/openapi/twtapi-com-payment-api-openapi.yml
- filename: twtapi-com-twitter-api-openapi.yml
  format: yaml
  label: twtapi-com Twitter API
  slug: twtapi-com-twitter-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/twtapi-com/openapi/twtapi-com-twitter-api-openapi.yml
- filename: twtapi-com-twtapi-backend-api-openapi.yml
  format: yaml
  label: twtapi-com TwtAPI Backend API
  slug: twtapi-com-twtapi-backend-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/twtapi-com/openapi/twtapi-com-twtapi-backend-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: 您不得利用本服务从事违法违规活动，包括但不限于：滥用接口进行爬虫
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
    llms_txt_url: https://twtapi.com/llms.txt
    x-probed: https://twtapi.com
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
name: twtapi-com
provenance_date: '2026-11-10'
provider_name: twtapi-com
provider_slug: twtapi-com
slug: twtapi-com-ai-preferences
source_date: '2026-11-10'
source_filename: twtapi-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://twtapi.com/zh/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: twtapi-com\naid: twtapi-com\nurl: https://twtapi.com/zh/terms/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: 您不得利用本服务从事违法违规活动，包括但不限于：滥用接口进行爬虫\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://twtapi.com/llms.txt\n  x-probed: https://twtapi.com\n"
source_yaml_url: https://artifacts.apis.io/twtapi-com/ai-preferences/twtapi-com-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from twtapi-com's own page on 2026-11-10.
synthetic: false
tags:
- Twitter
- X
- Data
- Search
- Monitoring
- Artificial Intelligence
---
