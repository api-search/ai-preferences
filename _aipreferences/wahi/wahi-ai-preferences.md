---
api_specs:
- filename: wahi-search-api-openapi.yml
  format: yaml
  label: Wahi Search API
  slug: wahi-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wahi/openapi/wahi-search-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You will not use automated means, including spiders, robots, crawlers, data mining tools, or the like to download or scrape data from the Site, directly or indirectly;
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
    llms_txt_url: https://wahi.com/llms.txt
    x-probed: https://wahi.com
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
name: Wahi
provenance_date: '2026-11-10'
provider_name: Wahi
provider_slug: wahi
slug: wahi-ai-preferences
source_date: '2026-11-10'
source_filename: wahi-ai-preferences.yml
source_heading: AI Preferences
source_page: https://wahi.com/ca/en/terms-of-use/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Wahi\naid: wahi\nurl: https://wahi.com/ca/en/terms-of-use/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: You will not use automated means, including spiders, robots, crawlers, data mining tools, or the like to\n    download or scrape data from the Site, directly or indirectly;\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url:\
  \ null\n  llms_txt_url: https://wahi.com/llms.txt\n  x-probed: https://wahi.com\n"
source_yaml_url: https://artifacts.apis.io/wahi/ai-preferences/wahi-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Wahi's own page on 2026-11-10.
synthetic: false
tags:
- Real Estate
- Canada
- Property Listings
- MLS
- Valuation
- AVM
- PropTech
- Rentals
- Brokerage
---
