---
api_specs:
- filename: owler-company-premium-api-api-openapi.yml
  format: yaml
  label: Owler Company Premium API
  slug: owler-company-premium-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/owler/openapi/owler-company-premium-api-api-openapi.yml
- filename: owler-competitor-premium-api-api-openapi.yml
  format: yaml
  label: Owler Competitor Premium API
  slug: owler-competitor-premium-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/owler/openapi/owler-competitor-premium-api-api-openapi.yml
- filename: owler-feed-api-api-openapi.yml
  format: yaml
  label: Owler Feed API
  slug: owler-feed-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/owler/openapi/owler-feed-api-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: any use of data mining, robots, or similar data gathering and extraction tools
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
    x-probed: https://corp.owler.com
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
name: Owler
provenance_date: '2026-11-10'
provider_name: Owler
provider_slug: owler
slug: owler-ai-preferences
source_date: '2026-11-10'
source_filename: owler-ai-preferences.yml
source_heading: AI Preferences
source_page: https://corp.owler.com/terms-conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Owler\naid: owler\nurl: https://corp.owler.com/terms-conditions\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: any use of data mining, robots, or similar data gathering and extraction tools\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://corp.owler.com\n"
source_yaml_url: https://artifacts.apis.io/owler/ai-preferences/owler-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Owler's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Company Intelligence
- Sales Intelligence
- Competitive Intelligence
- Business Data
- Data Licensing
- News Monitoring
- Market Research
- Firmographics
- Company Search
- Funding Data
---
