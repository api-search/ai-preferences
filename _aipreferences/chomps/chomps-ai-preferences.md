---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use any robot, spider, or other automatic device, process, or other means to crawl, scrape, or otherwise access our Services, for any purpose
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
    llms_txt_url: https://chomps.com/llms.txt
    x-probed: https://chomps.com
  train_ai:
    stance: prohibited
    text: use any robot, spider, or other automatic device, process, or other means to crawl, scrape, or otherwise access our Services, for any purpose, including monitoring or copying any of the material on our Services or in connection with the development of any artificial intelligence or machine learning algorithm, system, or technology
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Chomps
provenance_date: '2026-11-09'
provider_name: Chomps
provider_slug: chomps
slug: chomps-ai-preferences
source_date: '2026-11-09'
source_filename: chomps-ai-preferences.yml
source_heading: AI Preferences
source_page: https://chomps.com/pages/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Chomps\naid: chomps\nurl: https://chomps.com/pages/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: prohibited\n  text: use any robot, spider, or other automatic device, process, or other means to crawl, scrape, or otherwise\n    access our Services, for any purpose, including monitoring or copying any of the material on our Services or\n    in connection with the development of any artificial intelligence or machine learning algorithm, system, or\n    technology\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n\
  \  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use any robot, spider, or other automatic device, process, or other means to crawl, scrape, or otherwise\n    access our Services, for any purpose\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://chomps.com/llms.txt\n  x-probed: https://chomps.com\n"
source_yaml_url: https://artifacts.apis.io/chomps/ai-preferences/chomps-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Chomps's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Food
- Snacks
- Beef
- Paleo
---
