---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Customer will not use automated methods to crawl, scrape, or otherwise collect data from the website.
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
    llms_txt_url: https://www.opensesame.com/llms.txt
    x-probed: https://www.opensesame.com
  train_ai:
    stance: conditional
    text: improve, develop, train, fine-tune, and enhance AI Features and related technologies, provided that, except as necessary to provide the Offerings to Customer, OpenSesame will use Personal Data for improvement purposes only in aggregated, anonymized, or deidentified form
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Opensesame
provenance_date: '2026-11-10'
provider_name: Opensesame
provider_slug: opensesame
slug: opensesame-ai-preferences
source_date: '2026-11-10'
source_filename: opensesame-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.opensesame.com/legal
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Opensesame\naid: opensesame\nurl: https://www.opensesame.com/legal\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: improve, develop, train, fine-tune, and enhance AI Features and related technologies, provided that, except\n    as necessary to provide the Offerings to Customer, OpenSesame will use Personal Data for improvement purposes\n    only in aggregated, anonymized, or deidentified form\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Customer\
  \ will not use automated methods to crawl, scrape, or otherwise collect data from the website.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.opensesame.com/llms.txt\n  x-probed: https://www.opensesame.com\n"
source_yaml_url: https://artifacts.apis.io/opensesame/ai-preferences/opensesame-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Opensesame's own page on 2026-11-10.
synthetic: false
tags:
- Company
- E-Learning
- LMS
- Online Training
- Course Marketplace
- Corporate Training
- LMS Integration
- xAPI
- Applicative Saas
---
