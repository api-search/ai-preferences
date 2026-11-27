---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: access, search, scrape, or otherwise use any automated means (such as bots, spiders, or scrapers) to access the Service, except as permitted by a written agreement with Zerocater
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
    llms_txt_url: https://zerocater.com/llms.txt
    x-probed: https://zerocater.com
  train_ai:
    stance: allowed
    text: Zerocater may use your inputs, event details, preferences, or other non-personal data to generate outputs via AI Features and to improve our models, in accordance with our Privacy Policy.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Zerocater
provenance_date: '2026-11-10'
provider_name: Zerocater
provider_slug: zerocater
slug: zerocater-ai-preferences
source_date: '2026-11-10'
source_filename: zerocater-ai-preferences.yml
source_heading: AI Preferences
source_page: https://zerocater.com/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Zerocater\naid: zerocater\nurl: https://zerocater.com/terms/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: allowed\n  text: Zerocater may use your inputs, event details, preferences, or other non-personal data to generate outputs\n    via AI Features and to improve our models, in accordance with our Privacy Policy.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: access, search, scrape, or otherwise use any automated means (such as bots, spiders, or scrapers) to access\n\
  \    the Service, except as permitted by a written agreement with Zerocater\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://zerocater.com/llms.txt\n  x-probed: https://zerocater.com\n"
source_yaml_url: https://artifacts.apis.io/zerocater/ai-preferences/zerocater-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Zerocater's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Food and Beverage
- Catering
- Corporate Services
- Workplace
- Food Delivery
- Hospitality
- Artificial Intelligence
- Ordering
- Marketplace
---
