---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: (viii) access or search the Platform (or download any Accessible Data) through the use of any engine, software, tool, agent, device or mechanism (including spiders, robots, crawlers or any other similar data mining tools)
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
    x-probed: https://rwazi.com
  train_ai:
    stance: conditional
    text: improving the Platform (including without limitation training computational algorithms and machine learning models) specifically for you
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Rwazi
provenance_date: '2026-11-10'
provider_name: Rwazi
provider_slug: rwazi
slug: rwazi-ai-preferences
source_date: '2026-11-10'
source_filename: rwazi-ai-preferences.yml
source_heading: AI Preferences
source_page: https://rwazi.com/general-terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Rwazi\naid: rwazi\nurl: https://rwazi.com/general-terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: improving the Platform (including without limitation training computational algorithms and machine learning\n    models) specifically for you\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: (viii) access or search the Platform (or download any Accessible Data) through the use of any engine, software,\n    tool, agent, device or mechanism (including\
  \ spiders, robots, crawlers or any other similar data mining tools)\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://rwazi.com\n"
source_yaml_url: https://artifacts.apis.io/rwazi/ai-preferences/rwazi-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Rwazi's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Market Intelligence
- Consumer Data
- Decision AI
- Analytics
- Emerging Markets
- Data Provider
---
