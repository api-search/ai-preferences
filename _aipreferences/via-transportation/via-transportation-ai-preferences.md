---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use or enable the use of scraping, indexing, surveying, data mining, robots, web spiders, viruses or worms or other data gathering devices on or through the Via Service, including any program which may make multiple server requests per second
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
    x-probed: https://ridewithvia.com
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
name: Via Transportation
provenance_date: '2026-11-10'
provider_name: Via Transportation
provider_slug: via-transportation
slug: via-transportation-ai-preferences
source_date: '2026-11-10'
source_filename: via-transportation-ai-preferences.yml
source_heading: AI Preferences
source_page: https://ridewithvia.com/legal/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Via Transportation\naid: via-transportation\nurl: https://ridewithvia.com/legal/terms-of-use\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use or enable the use of scraping, indexing, surveying, data mining, robots, web spiders, viruses or worms\n    or other data gathering devices on or through the Via Service, including any program which may make multiple\n    server requests\
  \ per second\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://ridewithvia.com\n"
source_yaml_url: https://artifacts.apis.io/via-transportation/ai-preferences/via-transportation-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Via Transportation's own page on 2026-11-10.
synthetic: false
tags:
- Transportation
- Mobility
- On-Demand
- Public Transit
- Software
---
