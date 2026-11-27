---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: any use of data mining, robots, or similar data gathering and extraction tools is strictly prohibited.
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
    aipref_header: null
    content_signals: null
    llms_txt_url: https://www.vpersonalize.com/llms.txt
    x-probed: https://www.vpersonalize.com
  train_ai:
    stance: prohibited
    text: vPersonalize will not use your images for any purpose other than to service your requests.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: MyWear
provenance_date: '2026-11-10'
provider_name: MyWear
provider_slug: mywear
slug: mywear-ai-preferences
source_date: '2026-11-10'
source_filename: mywear-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.vpersonalize.com/terms-of-service.html
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: MyWear\naid: mywear\nurl: https://www.vpersonalize.com/terms-of-service.html\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: vPersonalize will not use your images for any purpose other than to service your requests.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: any use of data mining, robots, or similar data gathering and extraction tools is strictly prohibited.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: null\n\
  \  content_signals: null\n  ai_txt_url: null\n  llms_txt_url: https://www.vpersonalize.com/llms.txt\n  x-probed: https://www.vpersonalize.com\n"
source_yaml_url: https://artifacts.apis.io/mywear/ai-preferences/mywear-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from MyWear's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Consumer
- Apparel
- Manufacturing
- Customization
- Print on Demand
- E-Commerce
- Fashion
---
