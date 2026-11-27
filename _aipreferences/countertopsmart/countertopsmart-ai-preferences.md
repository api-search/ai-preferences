---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: unstated
    text: null
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: CountertopSmart may make available tools that allow Buyers to upload images and generate simulated or enhanced visualizations of countertop materials within a space
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.countertopsmart.com
  train_ai:
    stance: allowed
    text: (iii) develop, train, refine, and optimize machine learning models;
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: CountertopSmart
provenance_date: '2026-11-09'
provider_name: CountertopSmart
provider_slug: countertopsmart
slug: countertopsmart-ai-preferences
source_date: '2026-11-09'
source_filename: countertopsmart-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.countertopsmart.com/home/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: CountertopSmart\naid: countertopsmart\nurl: https://www.countertopsmart.com/home/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: allowed\n  text: (iii) develop, train, refine, and optimize machine learning models;\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: CountertopSmart may make available tools that allow Buyers to upload images and generate simulated or enhanced\n    visualizations of countertop materials within a space\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n\
  \  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.countertopsmart.com\n"
source_yaml_url: https://artifacts.apis.io/countertopsmart/ai-preferences/countertopsmart-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
summary_line: 2 quoted statements, read from CountertopSmart's own page on 2026-11-09.
synthetic: false
tags:
- Company
- E-Commerce
- Home Improvement
- Marketplace
- Countertops
---
