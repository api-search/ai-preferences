---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: access, search, or otherwise use any portion of the Service through the use of any engine, software, tool, agent, device, or mechanism (including spiders, robots, crawlers, and data mining tools) other than the software or search agents provided by Portola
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
    x-probed: https://www.tolans.com
  train_ai:
    stance: prohibited
    text: use the Service or any Output to develop or train any AI or machine learning model
  train_genai:
    stance: prohibited
    text: use the Service or any Output to develop or train any AI or machine learning model
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Tolan
provenance_date: '2026-11-10'
provider_name: Tolan
provider_slug: tolan
slug: tolan-ai-preferences
source_date: '2026-11-10'
source_filename: tolan-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.tolans.com/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Tolan\naid: tolan\nurl: https://www.tolans.com/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: use the Service or any Output to develop or train any AI or machine learning model\ntrain_genai:\n  stance: prohibited\n  text: use the Service or any Output to develop or train any AI or machine learning model\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: access, search, or otherwise use any portion of the Service through the use of any engine, software, tool,\n    agent, device,\
  \ or mechanism (including spiders, robots, crawlers, and data mining tools) other than the software\n    or search agents provided by Portola\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.tolans.com\n"
source_yaml_url: https://artifacts.apis.io/tolan/ai-preferences/tolan-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_actions
summary_line: 3 quoted statements, read from Tolan's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- AI Companion
- Consumer
- Mobile
- Conversational AI
- Emotional Support
- iOS
---
