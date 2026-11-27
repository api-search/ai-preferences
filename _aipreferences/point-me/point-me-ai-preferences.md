---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use any robot, spider, scraper, deep link or other similar automated data gathering or extraction tools, program, algorithm or methodology to access, acquire, copy or monitor our Services or Content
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
    llms_txt_url: https://www.point.me/llms.txt
    x-probed: https://www.point.me
  train_ai:
    stance: prohibited
    text: use our Services or any Content in connection with the training of machine learning or a neural network, deep learning or artificial intelligence system or software.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: POINT.ME
provenance_date: '2026-11-10'
provider_name: POINT.ME
provider_slug: point-me
slug: point-me-ai-preferences
source_date: '2026-11-10'
source_filename: point-me-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.point.me/terms-and-conditions/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: POINT.ME\naid: point-me\nurl: https://www.point.me/terms-and-conditions/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: use our Services or any Content in connection with the training of machine learning or a neural network,\n    deep learning or artificial intelligence system or software.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use any robot, spider, scraper, deep link or other similar automated data gathering or extraction tools,\n  \
  \  program, algorithm or methodology to access, acquire, copy or monitor our Services or Content\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://www.point.me/llms.txt\n  x-probed: https://www.point.me\n"
source_yaml_url: https://artifacts.apis.io/point-me/ai-preferences/point-me-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from POINT.ME's own page on 2026-11-10.
synthetic: false
tags:
- Travel
- Award Travel
- Loyalty
- Points and Miles
- Flights
- Rewards
- Embedded Finance
- Banking
- Search
- Company
- Loyalty & Incentives
---
