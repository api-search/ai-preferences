---
api_specs:
- filename: mobly-activations-api-openapi.yml
  format: yaml
  label: Mob.ly Activations API
  slug: mobly-activations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mobly/openapi/mobly-activations-api-openapi.yml
- filename: mobly-events-api-openapi.yml
  format: yaml
  label: Mob.ly Events API
  slug: mobly-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mobly/openapi/mobly-events-api-openapi.yml
- filename: mobly-industryevents-api-openapi.yml
  format: yaml
  label: Mob.ly Industry Events API
  slug: mobly-industryevents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mobly/openapi/mobly-industryevents-api-openapi.yml
- filename: mobly-leadactivityevents-api-openapi.yml
  format: yaml
  label: Mob.ly Lead Activity Events API
  slug: mobly-leadactivityevents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mobly/openapi/mobly-leadactivityevents-api-openapi.yml
- filename: mobly-leads-api-openapi.yml
  format: yaml
  label: Mob.ly Leads API
  slug: mobly-leads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mobly/openapi/mobly-leads-api-openapi.yml
- filename: mobly-tag-groups-api-openapi.yml
  format: yaml
  label: Mob.ly Tag Groups API
  slug: mobly-tag-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mobly/openapi/mobly-tag-groups-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: “crawl,” “scrape,” or “spider” any page, data, or portion of or relating to the Services (or any information, data or content made available through the Services), whether through use of manual or automated means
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
    x-probed: https://www.getmobly.com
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
name: Mob.ly
provenance_date: '2026-11-10'
provider_name: Mob.ly
provider_slug: mobly
slug: mobly-ai-preferences
source_date: '2026-11-10'
source_filename: mobly-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.getmobly.com/termsofuse
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Mob.ly\naid: mobly\nurl: https://www.getmobly.com/termsofuse\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: “crawl,” “scrape,” or “spider” any page, data, or portion of or relating to the Services (or any information,\n    data or content made available through the Services), whether through use of manual or automated means\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header:\
  \ false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.getmobly.com\n"
source_yaml_url: https://artifacts.apis.io/mobly/ai-preferences/mobly-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Mob.ly's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Event
- Event Marketing
- Lead Capture
- Lead Enrichment
- B2B
- Marketing
- Go-To-Market
- Artificial Intelligence
- CRM
- Marketing Automation
- Trade Shows
- Data Enrichment
---
