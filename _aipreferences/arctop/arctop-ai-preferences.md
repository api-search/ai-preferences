---
api_specs:
- filename: arctop-arctop-api-api-openapi.yml
  format: yaml
  label: Arctop Arctop API
  slug: arctop-arctop-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arctop/openapi/arctop-arctop-api-api-openapi.yml
- filename: arctop-dev-api-openapi.yml
  format: yaml
  label: Arctop Dev API
  slug: arctop-dev-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arctop/openapi/arctop-dev-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use any manual or automated software, devices or other processes (including but not limited to spiders, robots, scrapers, crawlers, avatars, data mining tools, or the like) to "scrape" or download data from any web pages contained in the Service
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
    content_signals: true
    llms_txt_url: https://arctop.com/llms.txt
    x-probed: https://arctop.com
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
name: Arctop
provenance_date: '2026-11-09'
provider_name: Arctop
provider_slug: arctop
slug: arctop-ai-preferences
source_date: '2026-11-09'
source_filename: arctop-ai-preferences.yml
source_heading: AI Preferences
source_page: https://arctop.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Arctop\naid: arctop\nurl: https://arctop.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use any manual or automated software, devices or other processes (including but not limited to spiders,\n    robots, scrapers, crawlers, avatars, data mining tools, or the like) to \"scrape\" or download data from any web\n    pages contained in the Service\nagent_purchases:\n  stance:\
  \ unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://arctop.com/llms.txt\n  x-probed: https://arctop.com\n"
source_yaml_url: https://artifacts.apis.io/arctop/ai-preferences/arctop-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Arctop's own page on 2026-11-09.
synthetic: false
tags:
- Brain-Computer Interface
- Neural Data
- API Platform
- Healthcare
- Research
---
