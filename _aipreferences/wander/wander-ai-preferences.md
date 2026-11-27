---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use any robot, spider, crawlers, scraper, or other automatic device, process, software or queries that intercepts, “mines,” scrapes, extracts, or otherwise accesses the Services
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
    ai_txt_url: https://www.wander.com/llms.txt
    aipref_header: false
    content_signals: true
    llms_txt_url: https://www.wander.com/llms.txt
    x-probed: https://www.wander.com
  train_ai:
    stance: conditional
    text: You may not access or use Wander’s services, including but not limited to its artificial intelligence-powered functionality, for the purpose of developing, training, or enhancing a competing product or service.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Wander
provenance_date: '2026-11-10'
provider_name: Wander
provider_slug: wander
slug: wander-ai-preferences
source_date: '2026-11-10'
source_filename: wander-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.wander.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Wander\naid: wander\nurl: https://www.wander.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: You may not access or use Wander’s services, including but not limited to its artificial intelligence-powered\n    functionality, for the purpose of developing, training, or enhancing a competing product or service.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use any robot, spider, crawlers, scraper, or other automatic device, process, software\
  \ or queries that intercepts,\n    “mines,” scrapes, extracts, or otherwise accesses the Services\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: https://www.wander.com/llms.txt\n  llms_txt_url: https://www.wander.com/llms.txt\n  x-probed: https://www.wander.com\n"
source_yaml_url: https://artifacts.apis.io/wander/ai-preferences/wander-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Wander's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Consumer
- Travel
- Hospitality
- Vacation Rentals
- Smart Homes
- Concierge
- Artificial Intelligence
---
