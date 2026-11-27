---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: conditional
    text: use any engine, software, tool, agent or other device or mechanism (including, without limitation, browsers, spiders, robots, avatars or intelligent agents) to navigate or search the Services to harvest or otherwise collect information from the Services to be used for any commercial purpose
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
    x-probed: https://cfl.ca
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
name: CFL scoreboard JSON
provenance_date: '2026-11-09'
provider_name: CFL scoreboard JSON
provider_slug: cfl
slug: cfl-ai-preferences
source_date: '2026-11-09'
source_filename: cfl-ai-preferences.yml
source_heading: AI Preferences
source_page: https://cfl.ca/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: CFL scoreboard JSON\naid: cfl\nurl: https://cfl.ca/terms-of-use\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: use any engine, software, tool, agent or other device or mechanism (including, without limitation, browsers,\n    spiders, robots, avatars or intelligent agents) to navigate or search the Services to harvest or otherwise collect\n    information from the Services to be used for any commercial\
  \ purpose\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://cfl.ca\n"
source_yaml_url: https://artifacts.apis.io/cfl/ai-preferences/cfl-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from CFL scoreboard JSON's own page on 2026-11-09.
synthetic: false
tags:
- Sports
- Football
- Canada
- Professional League
- Entertainment
---
