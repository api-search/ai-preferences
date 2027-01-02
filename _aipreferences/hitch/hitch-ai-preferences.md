---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: conditional
    text: use or launch any automated system, including, without limitation, "robots," "spiders," or "offline readers," that access the Platform in a manner that sends more request messages to the Company's servers in a given period of time than a human can reasonably produce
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
    content_signals: true
    llms_txt_url: https://www.hitch.com/llms.txt
    x-probed: https://www.hitch.com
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
name: Hitch
provenance_date: '2026-11-09'
provider_name: Hitch
provider_slug: hitch
slug: hitch-ai-preferences
source_date: '2026-11-09'
source_filename: hitch-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.hitch.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Hitch\naid: hitch\nurl: https://www.hitch.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: use or launch any automated system, including, without limitation, \"robots,\" \"spiders,\" or \"offline readers,\"\n    that access the Platform in a manner that sends more request messages to the Company's servers in a given period\n    of time than a human can reasonably produce\n\
  agent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://www.hitch.com/llms.txt\n  x-probed: https://www.hitch.com\n"
source_yaml_url: https://artifacts.apis.io/hitch/ai-preferences/hitch-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Hitch's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Ride Hailing
- Transportation
- Mobile App
- Long Distance
---
