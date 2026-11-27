---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You will not use any robot, spider, site search/retrieval application, or other manual or automatic device or process to download, access, crawl, scrape, retrieve, index, “data mine”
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
    x-probed: https://growtherapy.com
  train_ai:
    stance: prohibited
    text: You will not access, collect, or use any data from the Site, Services, or Grow Materials for purposes of creating, training, or improving a machine learning or artificial intelligence system
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Grow Therapy
provenance_date: '2026-11-09'
provider_name: Grow Therapy
provider_slug: grow-therapy
slug: grow-therapy-ai-preferences
source_date: '2026-11-09'
source_filename: grow-therapy-ai-preferences.yml
source_heading: AI Preferences
source_page: https://growtherapy.com/legal/terms-of-service/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Grow Therapy\naid: grow-therapy\nurl: https://growtherapy.com/legal/terms-of-service/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: You will not access, collect, or use any data from the Site, Services, or Grow Materials for purposes of\n    creating, training, or improving a machine learning or artificial intelligence system\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: You will not use any robot, spider, site search/retrieval application,\
  \ or other manual or automatic device\n    or process to download, access, crawl, scrape, retrieve, index, “data mine”\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://growtherapy.com\n"
source_yaml_url: https://artifacts.apis.io/grow-therapy/ai-preferences/grow-therapy-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Grow Therapy's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Mental Health
- Telehealth
- Healthcare
- Therapy
- Medication Management
- Insurance
- Marketplace
- Behavioral Health
---
