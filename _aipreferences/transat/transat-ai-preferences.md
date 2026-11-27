---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: without TTC’s prior written approval is prohibited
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
    x-probed: https://www.transat.com
  train_ai:
    stance: conditional
    text: The use of software, applications, computer programs, automated scripts, macros, spiders or other “screen scraping” software, robots, “bot” or any other technical means or device to copy, extract, aggregate, store, distribute or manipulate the Content on the Sites in order to engage in data mining or processing
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Transat
provenance_date: '2026-11-10'
provider_name: Transat
provider_slug: transat
slug: transat-ai-preferences
source_date: '2026-11-10'
source_filename: transat-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.transat.com/en-CA/website-terms-and-conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Transat\naid: transat\nurl: https://www.transat.com/en-CA/website-terms-and-conditions\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: The use of software, applications, computer programs, automated scripts, macros, spiders or other “screen\n    scraping” software, robots, “bot” or any other technical means or device to copy, extract, aggregate, store,\n    distribute or manipulate the Content on the Sites in order to engage in data mining or processing\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n \
  \ text: null\nagent_actions:\n  stance: conditional\n  text: without TTC’s prior written approval is prohibited\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.transat.com\n"
source_yaml_url: https://artifacts.apis.io/transat/ai-preferences/transat-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Transat's own page on 2026-11-10.
synthetic: false
tags:
- Travel
- Canada
- Aviation
- Airlines
- Distribution
- NDC
- Booking
- Tour Operator
- Corporate Travel
- GDS
---
