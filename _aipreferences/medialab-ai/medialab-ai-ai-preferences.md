---
api_specs:
- filename: medialab-ai-imgur-api.postman_collection.json
  format: json
  label: Imgur API
  slug: imgur-api
  spec_type: Postman
  url: https://artifacts.apis.io/medialab-ai/postman/medialab-ai-imgur-api.postman_collection.json
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: In connection with your use of our service (including, our App, Website, and UGC) you shall not engage in or use any data mining, robots, scraping or similar data gathering or extraction methods
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: prohibited
    text: you shall not engage in or use any data mining, robots, scraping or similar data gathering or extraction methods, including for any purposes related to AI machine learning/use on AI platforms.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://medialab.la
  train_ai:
    stance: prohibited
    text: you agree not to use, display, distribute, license, perform, publish, reproduce, duplicate, copy, create derivative works from, modify, sell, resell, exploit (including, without limitation, for A.I. machine learning purposes)
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: MediaLab.AI
provenance_date: '2026-11-10'
provider_name: MediaLab.AI
provider_slug: medialab-ai
slug: medialab-ai-ai-preferences
source_date: '2026-11-10'
source_filename: medialab-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://imgur.com/tos
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: MediaLab.AI\naid: medialab-ai\nurl: https://imgur.com/tos\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  sources:\n  - https://imgur.com/tos\n  - https://medialab.la/terms-of-service\ntrain_ai:\n  stance: prohibited\n  text: you agree not to use, display, distribute, license, perform, publish, reproduce, duplicate, copy, create\n    derivative works from, modify, sell, resell, exploit (including, without limitation, for A.I. machine learning\n    purposes)\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: prohibited\n  text: you shall not engage in or use any data mining, robots, scraping or similar data\
  \ gathering or extraction\n    methods, including for any purposes related to AI machine learning/use on AI platforms.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: In connection with your use of our service (including, our App, Website, and UGC) you shall not engage in\n    or use any data mining, robots, scraping or similar data gathering or extraction methods\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://medialab.la\n"
source_yaml_url: https://artifacts.apis.io/medialab-ai/ai-preferences/medialab-ai-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from MediaLab.AI's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Media
- Social
- Advertising
- Content
- Image
- Music
- Messaging
- Community
- Holding Company
---
