---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: attempt to access or search the Service or content available on the Service or download content from the Service through the use of any engine, software, tool, agent, device or mechanism (including spiders, robots, crawlers, data mining tools and the like)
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
    llms_txt_url: https://www.assured.com/llms.txt
    x-probed: https://www.assured.com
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
name: Assured
provenance_date: '2026-11-09'
provider_name: Assured
provider_slug: assured
slug: assured-ai-preferences
source_date: '2026-11-09'
source_filename: assured-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.assured.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Assured\naid: assured\nurl: https://www.assured.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: attempt to access or search the Service or content available on the Service or download content from the\n    Service through the use of any engine, software, tool, agent, device or mechanism (including spiders, robots,\n    crawlers, data mining tools and the like)\nagent_purchases:\n  stance:\
  \ unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.assured.com/llms.txt\n  x-probed: https://www.assured.com\n"
source_yaml_url: https://artifacts.apis.io/assured/ai-preferences/assured-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Assured's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Insurtech
- Insurance
- Claims
- Artificial Intelligence
- Property and Casualty
- Claims Automation
- FNOL
- Fraud Prevention
---
