---
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use manual or automated means, devices, or other processes such as robots, scrapers, spiders, or crawlers
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: provided that such technologies are not utilized to generate artificial intelligence-driven summaries, direct answers, or alternative or derivative content experiences
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.buzzfeed.com
  train_ai:
    stance: prohibited
    text: to train, fine-tune, develop, test, validate, or improve any machine learning, artificial intelligence, large language model, or similar system
  train_genai:
    stance: prohibited
    text: for the purpose of training, fine-tuning, developing, testing, validating, or improving any machine learning, artificial intelligence, large language model, or similar system
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: BuzzFeed
provenance_date: '2026-11-09'
provider_name: BuzzFeed
provider_slug: buzzfeed
slug: buzzfeed-ai-preferences
source_date: '2026-11-09'
source_filename: buzzfeed-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.buzzfeed.com/about/useragreement
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: BuzzFeed\naid: buzzfeed\nurl: https://www.buzzfeed.com/about/useragreement\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: to train, fine-tune, develop, test, validate, or improve any machine learning, artificial intelligence,\n    large language model, or similar system\ntrain_genai:\n  stance: prohibited\n  text: for the purpose of training, fine-tuning, developing, testing, validating, or improving any machine learning,\n    artificial intelligence, large language model, or similar system\nai_use:\n  stance: conditional\n  text: provided that such technologies are not utilized to generate\
  \ artificial intelligence-driven summaries, direct\n    answers, or alternative or derivative content experiences\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use manual or automated means, devices, or other processes such as robots, scrapers, spiders, or crawlers\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.buzzfeed.com\n"
source_yaml_url: https://artifacts.apis.io/buzzfeed/ai-preferences/buzzfeed-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
- agent_actions
summary_line: 4 quoted statements, read from BuzzFeed's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Media
- Publishing
- News
- Entertainment
- Content
- Advertising
---
