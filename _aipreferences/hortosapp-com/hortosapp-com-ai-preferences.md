---
api_specs:
- filename: hortosapp-com-quote-api-openapi.yml
  format: yaml
  label: hortosapp-com Quote API
  slug: hortosapp-com-quote-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hortosapp-com/openapi/hortosapp-com-quote-api-openapi.yml
- filename: hortosapp-com-search-api-openapi.yml
  format: yaml
  label: hortosapp-com Search API
  slug: hortosapp-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hortosapp-com/openapi/hortosapp-com-search-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: 'Do not: harvest or bulk-scrape the catalog;'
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
    llms_txt_url: https://us.hortosapp.com/llms.txt
    x-probed: https://hortosapp.com
  train_ai:
    stance: prohibited
    text: Crawling, copying or extracting the data in bulk, by any means, for any purpose including training models or building another directory, is not permitted without written permission.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: hortosapp-com
provenance_date: '2026-11-09'
provider_name: hortosapp-com
provider_slug: hortosapp-com
slug: hortosapp-com-ai-preferences
source_date: '2026-11-09'
source_filename: hortosapp-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://us.hortosapp.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: hortosapp-com\naid: hortosapp-com\nurl: https://us.hortosapp.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Crawling, copying or extracting the data in bulk, by any means, for any purpose including training models\n    or building another directory, is not permitted without written permission.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: 'Do not: harvest or bulk-scrape the catalog;'\nagent_purchases:\n  stance: unstated\n  text: null\n\
  signals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://us.hortosapp.com/llms.txt\n  x-probed: https://hortosapp.com\n"
source_yaml_url: https://artifacts.apis.io/hortosapp-com/ai-preferences/hortosapp-com-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from hortosapp-com's own page on 2026-11-09.
synthetic: false
tags:
- Agriculture
- Horticulture
- Marketplace
- Wholesale
- Plant Data
---
