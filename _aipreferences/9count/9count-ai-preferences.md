---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: collect information or data regarding other users, including email addresses or usernames, without their consent (e.g. using harvesting bots, robots, spiders, or scrapers)
  agent_onboarding:
    stance: conditional
    text: This includes creating accounts or collecting information in an automated way without our express permission.
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: Wink platform may use machine learning and algorithmic tools to suggest connections, filter content, or improve user experiences.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.getwinkapp.com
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
name: 9 Count
provenance_date: '2026-11-09'
provider_name: 9 Count
provider_slug: 9count
slug: 9count-ai-preferences
source_date: '2026-11-09'
source_filename: 9count-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.getwinkapp.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: 9 Count\naid: 9count\nurl: https://www.getwinkapp.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Wink platform may use machine learning and algorithmic tools to suggest connections, filter content, or\n    improve user experiences.\nagent_onboarding:\n  stance: conditional\n  text: This includes creating accounts or collecting information in an automated way without our express permission.\nagent_actions:\n  stance: prohibited\n  text: collect information or data regarding\
  \ other users, including email addresses or usernames, without their\n    consent (e.g. using harvesting bots, robots, spiders, or scrapers)\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.getwinkapp.com\n"
source_yaml_url: https://artifacts.apis.io/9count/ai-preferences/9count-ai-preferences.yml
stated_fields:
- ai_use
- agent_onboarding
- agent_actions
summary_line: 3 quoted statements, read from 9 Count's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Consumer App
- Social Network
- Dating
- Mobile App
- Social Discovery
- Consumer Internet
- Media and Entertainment
---
