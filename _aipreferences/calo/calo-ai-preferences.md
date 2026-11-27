---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use or attempt to use any engine, software, tool, agent, data, or other device or mechanism (including browsers, spiders, robots, avatars, or intelligent agents) to navigate or search the App
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: prohibited
    text: use a buying agent to conduct transactions on the App
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://calo.app/llms.txt
    x-probed: https://calo.app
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
name: Calo
provenance_date: '2026-11-09'
provider_name: Calo
provider_slug: calo
slug: calo-ai-preferences
source_date: '2026-11-09'
source_filename: calo-ai-preferences.yml
source_heading: AI Preferences
source_page: https://calo.app/en/terms-and-conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Calo\naid: calo\nurl: https://calo.app/en/terms-and-conditions\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use or attempt to use any engine, software, tool, agent, data, or other device or mechanism (including browsers,\n    spiders, robots, avatars, or intelligent agents) to navigate or search the App\nagent_purchases:\n  stance: prohibited\n  text: use a buying agent to conduct transactions\
  \ on the App\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://calo.app/llms.txt\n  x-probed: https://calo.app\n"
source_yaml_url: https://artifacts.apis.io/calo/ai-preferences/calo-ai-preferences.yml
stated_fields:
- agent_actions
- agent_purchases
summary_line: 2 quoted statements, read from Calo's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Food
- Meal Delivery
- Meal Plans
- Nutrition
- Health
- Subscription
- Food Tech
---
