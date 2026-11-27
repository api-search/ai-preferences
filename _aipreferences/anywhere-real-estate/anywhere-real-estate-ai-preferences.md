---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Scrape, build databases, or otherwise create permanent copies of such content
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
    aipref_header: null
    content_signals: null
    llms_txt_url: null
    x-probed: https://anywhere.re
  train_ai:
    stance: prohibited
    text: Use API Data for Artificial Intelligence (“AI”), machine learning, or other similar activities or solutions, including use to create AI- based models or algorithms, train or otherwise improve AI features or any large language model, without Anywhere’s express written consent
  train_genai:
    stance: prohibited
    text: train or otherwise improve AI features or any large language model, without Anywhere’s express written consent
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Anywhere Real Estate
provenance_date: '2026-11-09'
provider_name: Anywhere Real Estate
provider_slug: anywhere-real-estate
slug: anywhere-real-estate-ai-preferences
source_date: '2026-11-09'
source_filename: anywhere-real-estate-ai-preferences.yml
source_heading: AI Preferences
source_page: https://developers.anywhere.re/terms-use-api-license-agreement
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Anywhere Real Estate\naid: anywhere-real-estate\nurl: https://developers.anywhere.re/terms-use-api-license-agreement\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Use API Data for Artificial Intelligence (“AI”), machine learning, or other similar activities or solutions,\n    including use to create AI- based models or algorithms, train or otherwise improve AI features or any large\n    language model, without Anywhere’s express written consent\ntrain_genai:\n  stance: prohibited\n  text: train or otherwise improve AI features or any large language model, without Anywhere’s express written\
  \ consent\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Scrape, build databases, or otherwise create permanent copies of such content\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: null\n  content_signals: null\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://anywhere.re\n"
source_yaml_url: https://artifacts.apis.io/anywhere-real-estate/ai-preferences/anywhere-real-estate-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_actions
summary_line: 3 quoted statements, read from Anywhere Real Estate's own page on 2026-11-09.
synthetic: false
tags:
- Real Estate
- United States
- Property Listings
- MLS
- RESO
- Brokerage
- Franchising
- PropTech
- Title
- Escrow
- Relocation
- Leads
- Transaction
- Residential
---
