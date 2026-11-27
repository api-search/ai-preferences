---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use any manual or automated software, bots, spiders, or other information-gathering devices or programming routines to scrape, access, monitor, copy, or collect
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
    x-probed: https://www.vistracorp.com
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
name: Vistra
provenance_date: '2026-11-10'
provider_name: Vistra
provider_slug: vistra-energy
slug: vistra-energy-ai-preferences
source_date: '2026-11-10'
source_filename: vistra-energy-ai-preferences.yml
source_heading: AI Preferences
source_page: https://vistracorp.com/terms-of-use/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Vistra\naid: vistra-energy\nurl: https://vistracorp.com/terms-of-use/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use any manual or automated software, bots, spiders, or other information-gathering devices or programming\n    routines to scrape, access, monitor, copy, or collect\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n\
  \  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.vistracorp.com\n"
source_yaml_url: https://artifacts.apis.io/vistra-energy/ai-preferences/vistra-energy-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Vistra's own page on 2026-11-10.
synthetic: false
tags:
- Energy
- United States
- Utilities
- Electricity
- Natural Gas
- Power Generation
- Retail Energy
- Smart Metering
- Green Button
- Energy Markets
- Nuclear
- Solar
- Battery Storage
- Texas
- ERCOT
---
