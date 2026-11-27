---
api_specs:
- filename: cloro-dev-async-api-openapi.yml
  format: yaml
  label: cloro Async API
  slug: cloro-dev-async-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloro-dev/openapi/cloro-dev-async-api-openapi.yml
- filename: cloro-dev-countries-api-openapi.yml
  format: yaml
  label: cloro Countries API
  slug: cloro-dev-countries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloro-dev/openapi/cloro-dev-countries-api-openapi.yml
- filename: cloro-dev-credits-api-openapi.yml
  format: yaml
  label: cloro Credits API
  slug: cloro-dev-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloro-dev/openapi/cloro-dev-credits-api-openapi.yml
- filename: cloro-dev-monitor-api-openapi.yml
  format: yaml
  label: cloro Monitor API
  slug: cloro-dev-monitor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloro-dev/openapi/cloro-dev-monitor-api-openapi.yml
- filename: cloro-dev-states-api-openapi.yml
  format: yaml
  label: cloro States API
  slug: cloro-dev-states-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloro-dev/openapi/cloro-dev-states-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: You shall ensure that your use of the Services for automated data gathering activities (a) does not violate the applicable terms of service, robots.txt directives, or other access restrictions of the target website or platform
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: prohibited
    text: automated ticket purchasing or generating fraudulent advertising impressions, clicks, or other invalid advertising traffic
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: https://cloro.dev/llms.txt
    x-probed: https://cloro.dev
  train_ai:
    stance: conditional
    text: You shall not use the Services to develop, train, deploy, or operate any artificial intelligence system or model in a manner that violates Applicable Laws
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: cloro
provenance_date: '2026-11-09'
provider_name: Cloro Incorporation Ltd.
provider_slug: cloro-dev
slug: cloro-dev-ai-preferences
source_date: '2026-11-09'
source_filename: cloro-dev-ai-preferences.yml
source_heading: AI Preferences
source_page: https://cloro.dev/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: cloro\naid: cloro-dev\nurl: https://cloro.dev/terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: You shall not use the Services to develop, train, deploy, or operate any artificial intelligence system\n    or model in a manner that violates Applicable Laws\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: You shall ensure that your use of the Services for automated data gathering activities (a) does not violate\n    the applicable terms of service,\
  \ robots.txt directives, or other access restrictions of the target website or\n    platform\nagent_purchases:\n  stance: prohibited\n  text: automated ticket purchasing or generating fraudulent advertising impressions, clicks, or other invalid advertising\n    traffic\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://cloro.dev/llms.txt\n  x-probed: https://cloro.dev\n"
source_yaml_url: https://artifacts.apis.io/cloro-dev/ai-preferences/cloro-dev-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
- agent_purchases
summary_line: 3 quoted statements, read from cloro's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Search
- Artificial Intelligence
- Web Scraping
- SERP
- Generative Engine Optimization
- SEO
- Brand Monitoring
- Market Research
- Data Extraction
- MCP
---
