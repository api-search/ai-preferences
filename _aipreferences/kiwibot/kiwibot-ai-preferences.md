---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You will not use or launch any automated system (including “robots,” “spiders,” “offline readers,” or similar) that sends more requests to our servers in a given period than a human can reasonably produce using a conventional web browser.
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
    x-probed: https://robot.com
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
name: Kiwibot
provenance_date: '2026-11-09'
provider_name: Kiwibot
provider_slug: kiwibot
slug: kiwibot-ai-preferences
source_date: '2026-11-09'
source_filename: kiwibot-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.robot.com/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Kiwibot\naid: kiwibot\nurl: https://www.robot.com/terms-of-use\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: You will not use or launch any automated system (including “robots,” “spiders,” “offline readers,” or similar)\n    that sends more requests to our servers in a given period than a human can reasonably produce using a conventional\n    web browser.\nagent_purchases:\n  stance: unstated\n\
  \  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://robot.com\n"
source_yaml_url: https://artifacts.apis.io/kiwibot/ai-preferences/kiwibot-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Kiwibot's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Robotics
- Autonomous Vehicles
- Delivery
- Last Mile Delivery
- Logistics
- Warehouse Automation
- Advertising
- ROS
- Open Source
---
