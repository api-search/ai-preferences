---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: (b) systematically retrieve, scrape, crawl, harvest, mine, index, or extract Site Content or data through robots, spiders, scripts, automated devices, or manual processes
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
    x-probed: https://carawayhome.com
  train_ai:
    stance: prohibited
    text: (e) use Site Content or data to train, fine-tune, benchmark, validate, develop, or improve any artificial-intelligence, machine-learning, or competing product or service.
  train_genai:
    stance: prohibited
    text: (e) use Site Content or data to train, fine-tune, benchmark, validate, develop, or improve any artificial-intelligence, machine-learning, or competing product or service.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Caraway Home
provenance_date: '2026-11-09'
provider_name: Caraway Home
provider_slug: caraway-home
slug: caraway-home-ai-preferences
source_date: '2026-11-09'
source_filename: caraway-home-ai-preferences.yml
source_heading: AI Preferences
source_page: https://carawayhome.com/pages/terms-and-conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Caraway Home\naid: caraway-home\nurl: https://carawayhome.com/pages/terms-and-conditions\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: (e) use Site Content or data to train, fine-tune, benchmark, validate, develop, or improve any artificial-intelligence,\n    machine-learning, or competing product or service.\ntrain_genai:\n  stance: prohibited\n  text: (e) use Site Content or data to train, fine-tune, benchmark, validate, develop, or improve any artificial-intelligence,\n    machine-learning, or competing product or service.\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n\
  \  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: (b) systematically retrieve, scrape, crawl, harvest, mine, index, or extract Site Content or data through\n    robots, spiders, scripts, automated devices, or manual processes\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://carawayhome.com\n"
source_yaml_url: https://artifacts.apis.io/caraway-home/ai-preferences/caraway-home-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_actions
summary_line: 3 quoted statements, read from Caraway Home's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Cookware
- Home Goods
- Sustainable
- E-Commerce
---
