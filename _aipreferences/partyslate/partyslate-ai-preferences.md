---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Use automated tools to scrape or copy data from PartySlate without permission
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: Supporting AI-powered features
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.partyslate.com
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
name: PartySlate
provenance_date: '2026-11-10'
provider_name: PartySlate
provider_slug: partyslate
slug: partyslate-ai-preferences
source_date: '2026-11-10'
source_filename: partyslate-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.partyslate.com/legal/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: PartySlate\naid: partyslate\nurl: https://www.partyslate.com/legal/terms-of-use\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Supporting AI-powered features\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Use automated tools to scrape or copy data from PartySlate without permission\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed:\
  \ https://www.partyslate.com\n"
source_yaml_url: https://artifacts.apis.io/partyslate/ai-preferences/partyslate-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from PartySlate's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Event
- Event Planning
- Marketplace
- Venues
- Weddings
- Software-as-a-Service
- Vendors
---
