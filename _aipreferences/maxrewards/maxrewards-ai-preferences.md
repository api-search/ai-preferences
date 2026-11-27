---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: any access to the App by automated inquiry devices, robots, or repetitive data gathering and extraction tools, routines, scripts, or other mechanisms with similar functionality, is expressly prohibited.
  agent_onboarding:
    stance: prohibited
    text: use software or automated agents or scripts to produce multiple accounts on the App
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
    llms_txt_url: https://maxrewards.com/llms.txt
    x-probed: https://maxrewards.com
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
name: MaxRewards
provenance_date: '2026-11-10'
provider_name: MaxRewards
provider_slug: maxrewards
slug: maxrewards-ai-preferences
source_date: '2026-11-10'
source_filename: maxrewards-ai-preferences.yml
source_heading: AI Preferences
source_page: https://maxrewards.com/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: MaxRewards\naid: maxrewards\nurl: https://maxrewards.com/terms-of-use\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: use software or automated agents or scripts to produce multiple accounts on the App\nagent_actions:\n  stance: prohibited\n  text: any access to the App by automated inquiry devices, robots, or repetitive data gathering and extraction\n    tools, routines, scripts, or other mechanisms with similar functionality, is expressly prohibited.\n\
  agent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://maxrewards.com/llms.txt\n  x-probed: https://maxrewards.com\n"
source_yaml_url: https://artifacts.apis.io/maxrewards/ai-preferences/maxrewards-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
summary_line: 2 quoted statements, read from MaxRewards's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Fintech
- Credit Cards
- Rewards
- Personal Finance
- Consumer App
- Cashback
- Techstars
---
