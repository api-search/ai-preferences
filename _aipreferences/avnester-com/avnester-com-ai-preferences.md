---
api_specs:
- filename: avnester-com-public-api-openapi.yml
  format: yaml
  label: AVnester Public API
  slug: avnester-com-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avnester-com/openapi/avnester-com-public-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: scrape, crawl, or use automation against the Platform without written permission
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
    llms_txt_url: https://avnester.com/llms.txt
    x-probed: https://avnester.com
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
name: AVnester
provenance_date: '2026-11-09'
provider_name: AVnester
provider_slug: avnester-com
slug: avnester-com-ai-preferences
source_date: '2026-11-09'
source_filename: avnester-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://avnester.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: AVnester\naid: avnester-com\nurl: https://avnester.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: scrape, crawl, or use automation against the Platform without written permission\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://avnester.com/llms.txt\n  x-probed: https://avnester.com\n"
source_yaml_url: https://artifacts.apis.io/avnester-com/ai-preferences/avnester-com-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from AVnester's own page on 2026-11-09.
synthetic: false
tags:
- Real Estate
- Artificial Intelligence
- Property Listings
- India
- Marketplace
---
