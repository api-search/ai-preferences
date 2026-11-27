---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: (iv) access or use AI Search through automated means (including scraping, bots, crawlers, or similar tools)
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: AI Search is intended to help you explore and identify hotel options and related information based on the criteria you provide.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.wyndhamhotels.com/llms.txt
    x-probed: https://www.wyndhamhotels.com
  train_ai:
    stance: prohibited
    text: use AI Search to develop, train, or improve any product or service (including any artificial intelligence or machine learning models)
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Wyndham Hotels & Resorts
provenance_date: '2026-11-10'
provider_name: Wyndham Hotels & Resorts
provider_slug: wyndham-hotels
slug: wyndham-hotels-ai-preferences
source_date: '2026-11-10'
source_filename: wyndham-hotels-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.wyndhamhotels.com/about-us/terms-of-use-more-info
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Wyndham Hotels & Resorts\naid: wyndham-hotels\nurl: https://www.wyndhamhotels.com/about-us/terms-of-use-more-info\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: prohibited\n  text: use AI Search to develop, train, or improve any product or service (including any artificial intelligence\n    or machine learning models)\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: AI Search is intended to help you explore and identify hotel options and related information based on the\n    criteria you provide.\nagent_onboarding:\n  stance: unstated\n  text: null\n\
  agent_actions:\n  stance: prohibited\n  text: (iv) access or use AI Search through automated means (including scraping, bots, crawlers, or similar tools)\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.wyndhamhotels.com/llms.txt\n  x-probed: https://www.wyndhamhotels.com\n"
source_yaml_url: https://artifacts.apis.io/wyndham-hotels/ai-preferences/wyndham-hotels-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Wyndham Hotels & Resorts's own page on 2026-11-10.
synthetic: false
tags:
- Travel
- United States
- Hospitality
- Hotels
- Booking
- Franchising
- Distribution
- Loyalty
- GDS
---
