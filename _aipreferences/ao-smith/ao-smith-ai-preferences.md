---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: using or attempting to use any engine, software, tool, agent or other device or mechanism (including, without limitation, browsers, spiders, robots, avatars and intelligent agents) to navigate or search the Services other than the search engine and search agents available from the Company on the Services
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
    x-probed: https://www.aosmith.com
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
name: AO Smith
provenance_date: '2026-11-09'
provider_name: AO Smith
provider_slug: ao-smith
slug: ao-smith-ai-preferences
source_date: '2026-11-09'
source_filename: ao-smith-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.aosmith.com/terms-and-conditions.html
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: AO Smith\naid: ao-smith\nurl: https://www.aosmith.com/terms-and-conditions.html\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: using or attempting to use any engine, software, tool, agent or other device or mechanism (including, without\n    limitation, browsers, spiders, robots, avatars and intelligent agents) to navigate or search the Services other\n    than the search engine and search agents\
  \ available from the Company on the Services\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.aosmith.com\n"
source_yaml_url: https://artifacts.apis.io/ao-smith/ai-preferences/ao-smith-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from AO Smith's own page on 2026-11-09.
synthetic: false
tags:
- IoT
- Manufacturing
- Smart Home
- Water Heaters
- Connected Products
- Water Treatment
- Boilers
- Consumer Hardware
---
