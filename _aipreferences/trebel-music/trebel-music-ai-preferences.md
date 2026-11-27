---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Crawl, scrape, harvest, or otherwise access or collect data or information from the Services, whether manually or through any automated means (including bots, scrapers, spiders, scripts, or other automation tools);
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
    x-probed: https://home.trebel.io
  train_ai:
    stance: prohibited
    text: Use any part of the Services to train, develop, or ingest into any machine learning model, artificial intelligence system, or similar technology;
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: TREBEL Music
provenance_date: '2026-11-10'
provider_name: TREBEL Music
provider_slug: trebel-music
slug: trebel-music-ai-preferences
source_date: '2026-11-10'
source_filename: trebel-music-ai-preferences.yml
source_heading: AI Preferences
source_page: https://home.trebel.io/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: TREBEL Music\naid: trebel-music\nurl: https://home.trebel.io/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Use any part of the Services to train, develop, or ingest into any machine learning model, artificial intelligence\n    system, or similar technology;\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Crawl, scrape, harvest, or otherwise access or collect data or information from the Services, whether manually\n    or through\
  \ any automated means (including bots, scrapers, spiders, scripts, or other automation tools);\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://home.trebel.io\n"
source_yaml_url: https://artifacts.apis.io/trebel-music/ai-preferences/trebel-music-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from TREBEL Music's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Music
- Music Streaming
- Media
- Entertainment
- Mobile App
- Advertising
- Consumer
---
