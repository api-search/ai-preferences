---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: you shall not use any manual or automated software, devices, or other processes (including but not limited to spiders, robots, scrapers, crawlers, avatars, data mining tools or the like)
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
    x-probed: https://www.people.inc
  train_ai:
    stance: prohibited
    text: you shall not use any data from the Services for the development of any software program (including but not limited to training a machine learning or artificial intelligence (AI) system)
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Dotdash Meredith / People Inc
provenance_date: '2026-11-10'
provider_name: Dotdash Meredith / People Inc
provider_slug: meredith
slug: meredith-ai-preferences
source_date: '2026-11-10'
source_filename: meredith-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.people.inc/brands-termsofservice
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Dotdash Meredith / People Inc\naid: meredith\nurl: https://www.people.inc/brands-termsofservice\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: you shall not use any data from the Services for the development of any software program (including but\n    not limited to training a machine learning or artificial intelligence (AI) system)\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: you shall not use any manual or automated software, devices, or other\
  \ processes (including but not limited\n    to spiders, robots, scrapers, crawlers, avatars, data mining tools or the like)\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.people.inc\n"
source_yaml_url: https://artifacts.apis.io/meredith/ai-preferences/meredith-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Dotdash Meredith / People Inc's own page on 2026-11-10.
synthetic: false
tags:
- Media
- Publishing
- Magazines
- Content
- Advertising
- Contextual Advertising
- Lifestyle
- News
- RSS
- Sitemap
- Robots
- AI Policy
- IaC
---
