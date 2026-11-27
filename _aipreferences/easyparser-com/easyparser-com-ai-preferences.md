---
api_specs:
- filename: easyparser-com-amazon-api-openapi.yml
  format: yaml
  label: easyparser-com Amazon API
  slug: easyparser-com-amazon-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/easyparser-com/openapi/easyparser-com-amazon-api-openapi.yml
- filename: easyparser-com-bulk-api-openapi.yml
  format: yaml
  label: easyparser-com Bulk API
  slug: easyparser-com-bulk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/easyparser-com/openapi/easyparser-com-bulk-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Access non-public or paywalled content, or circumvent robots.txt or other technical protections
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
    llms_txt_url: https://easyparser.com/llms.txt
    x-probed: https://easyparser.com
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
name: easyparser-com
provenance_date: '2026-11-09'
provider_name: easyparser-com
provider_slug: easyparser-com
slug: easyparser-com-ai-preferences
source_date: '2026-11-09'
source_filename: easyparser-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://easyparser.com/policies/terms-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: easyparser-com\naid: easyparser-com\nurl: https://easyparser.com/policies/terms-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Access non-public or paywalled content, or circumvent robots.txt or other technical protections\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://easyparser.com/llms.txt\n\
  \  x-probed: https://easyparser.com\n"
source_yaml_url: https://artifacts.apis.io/easyparser-com/ai-preferences/easyparser-com-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from easyparser-com's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Amazon
- Web Scraping
- Real-Time
- Data Extraction
---
