---
api_specs:
- filename: dataedo-public-api-openapi.yml
  format: yaml
  label: Dataedo Public API
  slug: dataedo-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dataedo/openapi/dataedo-public-api-openapi.yml
- filename: dataedo-public-api-openapi.yml
  format: yaml
  label: Dataedo Public API
  slug: dataedo-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dataedo/openapi/dataedo-public-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: will not use automated means, including spiders, robots, crawlers, data mining tools, or the like to download or scrape data from the Websites or Content, except for Internet search engines and non-commercial public archives that comply with our robots.txt file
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
    x-probed: https://dataedo.com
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
name: Dataedo
provenance_date: '2026-11-09'
provider_name: Dataedo
provider_slug: dataedo
slug: dataedo-ai-preferences
source_date: '2026-11-09'
source_filename: dataedo-ai-preferences.yml
source_heading: AI Preferences
source_page: https://dataedo.com/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Dataedo\naid: dataedo\nurl: https://dataedo.com/terms-of-use\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: will not use automated means, including spiders, robots, crawlers, data mining tools, or the like to download\n    or scrape data from the Websites or Content, except for Internet search engines and non-commercial public archives\n    that comply with our robots.txt file\nagent_purchases:\n\
  \  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://dataedo.com\n"
source_yaml_url: https://artifacts.apis.io/dataedo/ai-preferences/dataedo-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Dataedo's own page on 2026-11-09.
synthetic: false
tags:
- Data Governance
- Data Quality
- Metadata Management
- Data Catalog
- Business Intelligence
---
