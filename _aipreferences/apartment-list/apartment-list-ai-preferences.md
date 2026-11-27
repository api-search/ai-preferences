---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use any robot, spider, or other automatic device, process, or means to access the Service for any purpose, including monitoring or copying any of the material on the website.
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
    x-probed: https://www.apartmentlist.com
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
name: Apartment List
provenance_date: '2026-11-09'
provider_name: Apartment List
provider_slug: apartment-list
slug: apartment-list-ai-preferences
source_date: '2026-11-09'
source_filename: apartment-list-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.apartmentlist.com/about/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Apartment List\naid: apartment-list\nurl: https://www.apartmentlist.com/about/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use any robot, spider, or other automatic device, process, or means to access the Service for any purpose,\n    including monitoring or copying any of the material on the website.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n\
  \  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.apartmentlist.com\n"
source_yaml_url: https://artifacts.apis.io/apartment-list/ai-preferences/apartment-list-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Apartment List's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Rentals
- Real Estate
- Housing
- Apartments
- Marketplace
- PropTech
- Consumer
---
