---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Attempt to access or search the Services or Content or download Content from the Services through the use of any engine, software, tool, agent, device or mechanism (including spiders, robots, crawlers, data mining tools or the like) other than the software and/or search agents provided by Seated or other generally available third party web browsers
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
    x-probed: https://www.seated.com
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
name: Seated
provenance_date: '2026-11-10'
provider_name: Seated
provider_slug: seated
slug: seated-ai-preferences
source_date: '2026-11-10'
source_filename: seated-ai-preferences.yml
source_heading: AI Preferences
source_page: https://support.seated.com/en/articles/13944961-terms-conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Seated\naid: seated\nurl: https://support.seated.com/en/articles/13944961-terms-conditions\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Attempt to access or search the Services or Content or download Content from the Services through the use\n    of any engine, software, tool, agent, device or mechanism (including spiders, robots, crawlers, data mining\n    tools or the like) other than the software\
  \ and/or search agents provided by Seated or other generally available\n    third party web browsers\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.seated.com\n"
source_yaml_url: https://artifacts.apis.io/seated/ai-preferences/seated-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Seated's own page on 2026-11-10.
synthetic: false
tags:
- Live Events
- Concerts
- Ticketing
- Artists
- Venues
- tour dates
- fan notifications
- Presales
- Music
- Entertainment
---
