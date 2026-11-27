---
api_specs:
- filename: zdnet-ai-api-openapi.yml
  format: yaml
  label: ZDNet AI API
  slug: zdnet-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zdnet/openapi/zdnet-ai-api-openapi.yml
- filename: zdnet-cloud-api-openapi.yml
  format: yaml
  label: ZDNet Cloud API
  slug: zdnet-cloud-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zdnet/openapi/zdnet-cloud-api-openapi.yml
- filename: zdnet-news-api-openapi.yml
  format: yaml
  label: ZDNet News API
  slug: zdnet-news-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zdnet/openapi/zdnet-news-api-openapi.yml
- filename: zdnet-security-api-openapi.yml
  format: yaml
  label: ZDNet Security API
  slug: zdnet-security-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zdnet/openapi/zdnet-security-api-openapi.yml
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use any robot, spider, site search and/or retrieval application, or other device to crawl, scrape
  agent_onboarding:
    stance: prohibited
    text: Creating a Member account if you are under the age of 13 outside of the European Union and European Economic Area or 16 in the European Union and European Economic Area, under automated means or under false or fraudulent pretenses constitutes unauthorized use of the Services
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
    x-probed: https://www.zdnet.com
  train_ai:
    stance: prohibited
    text: in connection with the development or operation of any software program, including but not limited to any artificial intelligence or machine learning model
  train_genai:
    stance: prohibited
    text: in connection with the development or operation of any software program, including but not limited to any artificial intelligence or machine learning model
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: ZDNet
provenance_date: '2026-11-10'
provider_name: ZDNet
provider_slug: zdnet
slug: zdnet-ai-preferences
source_date: '2026-11-10'
source_filename: zdnet-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.ziffdavis.com/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: ZDNet\naid: zdnet\nurl: https://www.ziffdavis.com/terms-of-use\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: prohibited\n  text: in connection with the development or operation of any software program, including but not limited to any\n    artificial intelligence or machine learning model\ntrain_genai:\n  stance: prohibited\n  text: in connection with the development or operation of any software program, including but not limited to any\n    artificial intelligence or machine learning model\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: Creating\
  \ a Member account if you are under the age of 13 outside of the European Union and European Economic\n    Area or 16 in the European Union and European Economic Area, under automated means or under false or fraudulent\n    pretenses constitutes unauthorized use of the Services\nagent_actions:\n  stance: prohibited\n  text: use any robot, spider, site search and/or retrieval application, or other device to crawl, scrape\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.zdnet.com\n"
source_yaml_url: https://artifacts.apis.io/zdnet/ai-preferences/zdnet-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_onboarding
- agent_actions
summary_line: 4 quoted statements, read from ZDNet's own page on 2026-11-10.
synthetic: false
tags:
- Enterprise IT
- Media
- Technology News
---
