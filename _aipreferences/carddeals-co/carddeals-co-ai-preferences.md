---
api_specs:
- filename: carddeals-co-gift-card-deals-api-openapi.yml
  format: yaml
  label: CardDeals Gift-card deals API
  slug: carddeals-co-gift-card-deals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carddeals-co/openapi/carddeals-co-gift-card-deals-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Scrape, crawl, or use automated means to access the Service without our written permission, except through the public deal API, MCP server, and machine-readable files we publish for that purpose (within their rate limits) and search engine crawling permitted by our robots.txt file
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
    llms_txt_url: https://carddeals.co/llms.txt
    x-probed: https://carddeals.co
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
name: CardDeals
provenance_date: '2026-11-09'
provider_name: CardDeals
provider_slug: carddeals-co
slug: carddeals-co-ai-preferences
source_date: '2026-11-09'
source_filename: carddeals-co-ai-preferences.yml
source_heading: AI Preferences
source_page: https://carddeals.co/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: CardDeals\naid: carddeals-co\nurl: https://carddeals.co/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Scrape, crawl, or use automated means to access the Service without our written permission, except through\n    the public deal API, MCP server, and machine-readable files we publish for that purpose (within their rate limits)\n    and search engine crawling permitted by our robots.txt\
  \ file\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://carddeals.co/llms.txt\n  x-probed: https://carddeals.co\n"
source_yaml_url: https://artifacts.apis.io/carddeals-co/ai-preferences/carddeals-co-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from CardDeals's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Gift Cards
- Comparison
- Discounts
- E-Commerce
- Real-Time
---
