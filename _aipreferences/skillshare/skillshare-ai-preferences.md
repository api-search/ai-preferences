---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: You will not use any robots, spiders, or similar data mining, data gathering, extraction tools, or manual processes to collect, gather, or copy any content or data on or related to the Service in a manner not authorized by Skillshare in writing.
  agent_onboarding:
    stance: prohibited
    text: Accounts registered by “bots” or other automated methods are not permitted.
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
    x-probed: https://www.skillshare.com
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
name: Skillshare
provenance_date: '2026-11-10'
provider_name: Skillshare
provider_slug: skillshare
slug: skillshare-ai-preferences
source_date: '2026-11-10'
source_filename: skillshare-ai-preferences.yml
source_heading: AI Preferences
source_page: https://legal.skillshare.com/hc/en-us/articles/27194932901645-Skillshare-Terms-of-Service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Skillshare\naid: skillshare\nurl: https://legal.skillshare.com/hc/en-us/articles/27194932901645-Skillshare-Terms-of-Service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: Accounts registered by “bots” or other automated methods are not permitted.\nagent_actions:\n  stance: conditional\n  text: You will not use any robots, spiders, or similar data mining, data gathering, extraction tools, or manual\n    processes to collect,\
  \ gather, or copy any content or data on or related to the Service in a manner not authorized\n    by Skillshare in writing.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.skillshare.com\n"
source_yaml_url: https://artifacts.apis.io/skillshare/ai-preferences/skillshare-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
summary_line: 2 quoted statements, read from Skillshare's own page on 2026-11-10.
synthetic: false
tags:
- E-Learning
- Creative Education
- Video Courses
- Subscription Learning
- Creator Economy
- Skill Development
- Project-Based Learning
- Design Education
- Marketplace
---
