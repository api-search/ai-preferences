---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: retrieves, scrapes, or indexes an Online Service or via the Online Services, any content or material using an automated device, software, process or other similar means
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
    x-probed: https://www.sydneyairport.com.au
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
name: Sydney Airport
provenance_date: '2026-11-10'
provider_name: Sydney Airport
provider_slug: sydney-airport
slug: sydney-airport-ai-preferences
source_date: '2026-11-10'
source_filename: sydney-airport-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.sydneyairport.com.au/info-sheet/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Sydney Airport\naid: sydney-airport\nurl: https://www.sydneyairport.com.au/info-sheet/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: retrieves, scrapes, or indexes an Online Service or via the Online Services, any content or material using\n    an automated device, software, process or other similar means\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n\
  \  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.sydneyairport.com.au\n"
source_yaml_url: https://artifacts.apis.io/sydney-airport/ai-preferences/sydney-airport-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Sydney Airport's own page on 2026-11-10.
synthetic: false
tags:
- Travel
- Australia
- Airports
- Aviation
- Airport Infrastructure
- Transportation
- Flight Information
- Passenger Experience
---
