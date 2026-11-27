---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: You must not access, monitor, extract data from, query, interact with, or submit bookings through our websites or mobile apps using any automated means
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: conditional
    text: or submit bookings through our websites or mobile apps using any automated means
  ai_use:
    stance: conditional
    text: including robots, spiders, scripts, bots, scraping tools, artificial intelligence systems, machine learning tools, large language models
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.virginaustralia.com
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
name: Virgin Australia
provenance_date: '2026-11-10'
provider_name: Virgin Australia
provider_slug: virgin-australia
slug: virgin-australia-ai-preferences
source_date: '2026-11-10'
source_filename: virgin-australia-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.virginaustralia.com/au/en/about-us/policies/legal/terms-of-use/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Virgin Australia\naid: virgin-australia\nurl: https://www.virginaustralia.com/au/en/about-us/policies/legal/terms-of-use/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  sources:\n  - https://www.virginaustralia.com/au/en/about-us/policies/legal/terms-of-use/\n  - https://www.virginaustralia.com/au/en/about-us/policies/legal/terms-of-use/chatgpt-app/\n  - https://www.virginaustralia.com/au/en/travel-info/flying-with-us/agency-hub/travel-agent-main-agreement/\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: including robots, spiders, scripts,\
  \ bots, scraping tools, artificial intelligence systems, machine learning\n    tools, large language models\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: You must not access, monitor, extract data from, query, interact with, or submit bookings through our websites\n    or mobile apps using any automated means\nagent_purchases:\n  stance: conditional\n  text: or submit bookings through our websites or mobile apps using any automated means\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.virginaustralia.com\n"
source_yaml_url: https://artifacts.apis.io/virgin-australia/ai-preferences/virgin-australia-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
- agent_purchases
summary_line: 3 quoted statements, read from Virgin Australia's own page on 2026-11-10.
synthetic: false
tags:
- Travel
- Australia
- Aviation
- Airlines
- Distribution
- GDS
- NDC
- Booking
- Loyalty
- Corporate Travel
---
