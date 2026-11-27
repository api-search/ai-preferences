---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: by using any manual process or robot, spider or other automatic device, process or means to monitor, circumvent, modify, reverse engineer, sub-license, scrape, index, frame, mirror, sell or copy the Site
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
    x-probed: https://view.com.au
  train_ai:
    stance: allowed
    text: User Content you post to the Site when using our AI features may be used to improve and train our AI systems.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: View.com.au
provenance_date: '2026-11-10'
provider_name: View.com.au
provider_slug: view-com-au
slug: view-com-au-ai-preferences
source_date: '2026-11-10'
source_filename: view-com-au-ai-preferences.yml
source_heading: AI Preferences
source_page: https://view.com.au/terms-of-use/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: View.com.au\naid: view-com-au\nurl: https://view.com.au/terms-of-use/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: allowed\n  text: User Content you post to the Site when using our AI features may be used to improve and train our AI systems.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: by using any manual process or robot, spider or other automatic device, process or means to monitor, circumvent,\n    modify, reverse engineer, sub-license, scrape, index, frame,\
  \ mirror, sell or copy the Site\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://view.com.au\n"
source_yaml_url: https://artifacts.apis.io/view-com-au/ai-preferences/view-com-au-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from View.com.au's own page on 2026-11-10.
synthetic: false
tags:
- Real Estate
- Australia
- Property Listings
- Property Portal
- PropTech
- Rentals
- Off-Market Property Data
- MCP
- Agent-Native
---
