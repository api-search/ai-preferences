---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use any robot, spider, crawlers, scraper, or other automatic device, process, software or queries that intercepts, "mines," scrapes, extracts, or otherwise accesses the Services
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
    llms_txt_url: https://www.doctronic.ai/llms.txt
    x-probed: https://www.doctronic.ai
  train_ai:
    stance: conditional
    text: exploiting the Services to develop products, models or services that compete with the Services
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Doctronic
provenance_date: '2026-11-09'
provider_name: Doctronic
provider_slug: doctronic
slug: doctronic-ai-preferences
source_date: '2026-11-09'
source_filename: doctronic-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.doctronic.ai/terms-of-service/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Doctronic\naid: doctronic\nurl: https://www.doctronic.ai/terms-of-service/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: conditional\n  text: exploiting the Services to develop products, models or services that compete with the Services\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use any robot, spider, crawlers, scraper, or other automatic device, process, software or queries that intercepts,\n    \"mines,\" scrapes, extracts, or otherwise\
  \ accesses the Services\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.doctronic.ai/llms.txt\n  x-probed: https://www.doctronic.ai\n"
source_yaml_url: https://artifacts.apis.io/doctronic/ai-preferences/doctronic-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Doctronic's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Health
- Telehealth
- Artificial Intelligence
- Healthcare
- Digital Health
- Consumer
---
