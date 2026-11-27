---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: (viii) use any manual and/or automated software, devices and/or other processes (including but not limited to spiders, robots, scrapers, crawlers, avatars or the like)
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
    llms_txt_url: https://www.rocket.new/llms.txt
    x-probed: https://www.rocket.new
  train_ai:
    stance: conditional
    text: If you are a free user of Rocket Services, you agree that we shall be entitled and duly authorized to use your app and other data to showcase your work on our website and services and to train and/or enhance our model.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Rocket
provenance_date: '2026-11-10'
provider_name: Rocket
provider_slug: rocket
slug: rocket-ai-preferences
source_date: '2026-11-10'
source_filename: rocket-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.rocket.new/terms-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Rocket\naid: rocket\nurl: https://www.rocket.new/terms-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: If you are a free user of Rocket Services, you agree that we shall be entitled and duly authorized to use\n    your app and other data to showcase your work on our website and services and to train and/or enhance our model.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: (viii) use any manual and/or automated software, devices and/or other\
  \ processes (including but not limited\n    to spiders, robots, scrapers, crawlers, avatars or the like)\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://www.rocket.new/llms.txt\n  x-probed: https://www.rocket.new\n"
source_yaml_url: https://artifacts.apis.io/rocket/ai-preferences/rocket-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Rocket's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- App Builder
- No-Code
- Low-Code
- Developer Tools
- Web Development
- Mobile Development
- Generative AI
---
