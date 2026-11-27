---
api_specs:
- filename: soothe-health-api-openapi.yml
  format: yaml
  label: Soothe Health API
  slug: soothe-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soothe/openapi/soothe-health-api-openapi.yml
- filename: soothe-manifest-json-api-openapi.yml
  format: yaml
  label: Soothe Manifest.json API
  slug: soothe-manifest-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soothe/openapi/soothe-manifest-json-api-openapi.yml
- filename: soothe-soothe-help-center-mirror-api-openapi.yml
  format: yaml
  label: Soothe Soothe Help Center Mirror API
  slug: soothe-soothe-help-center-mirror-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soothe/openapi/soothe-soothe-help-center-mirror-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: (l) use any means to scrape or crawl any Web pages or Content contained in the Websites or Apps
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
    x-probed: https://www.soothe.com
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
name: Soothe
provenance_date: '2026-11-10'
provider_name: Soothe
provider_slug: soothe
slug: soothe-ai-preferences
source_date: '2026-11-10'
source_filename: soothe-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.soothe.com/terms-and-conditions/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Soothe\naid: soothe\nurl: https://www.soothe.com/terms-and-conditions/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: (l) use any means to scrape or crawl any Web pages or Content contained in the Websites or Apps\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed:\
  \ https://www.soothe.com\n"
source_yaml_url: https://artifacts.apis.io/soothe/ai-preferences/soothe-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Soothe's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Wellness
- Health and Wellness
- Massage
- Marketplace
- On-Demand Services
- Beauty
- Corporate Wellness
- Hospitality
- Consumer Services
- Local Services
- Booking
---
