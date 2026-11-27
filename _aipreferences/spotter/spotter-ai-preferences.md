---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use any means to scrape or crawl any Web pages contained in the Site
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
    x-probed: https://www.spotter.com
  train_ai:
    stance: prohibited
    text: engage in spidering or harvesting, or participate in the use of software, including spyware, designed to collect data from the Site or Services, including to develop or improve any software program, algorithm, or machine learning or artificial intelligence model
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Spotter
provenance_date: '2026-11-10'
provider_name: Spotter
provider_slug: spotter
slug: spotter-ai-preferences
source_date: '2026-11-10'
source_filename: spotter-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.spotter.com/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Spotter\naid: spotter\nurl: https://www.spotter.com/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: engage in spidering or harvesting, or participate in the use of software, including spyware, designed to\n    collect data from the Site or Services, including to develop or improve any software program, algorithm, or\n    machine learning or artificial intelligence model\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use any means\
  \ to scrape or crawl any Web pages contained in the Site\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.spotter.com\n"
source_yaml_url: https://artifacts.apis.io/spotter/ai-preferences/spotter-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Spotter's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Consumer
- Creator Economy
- Media
- YouTube
- Video
- Marketing
- Content
- Creators
- Artificial Intelligence
---
