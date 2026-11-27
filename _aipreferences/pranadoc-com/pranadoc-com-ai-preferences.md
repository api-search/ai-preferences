---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use any robot, spider, scraper, data mining tool, data gathering or extraction tool, or any other automated means, to access, collect, copy or record the Services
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
    llms_txt_url: https://www.pranadoc.com/llms.txt
    x-probed: https://pranadoc.com
  train_ai:
    stance: conditional
    text: Prana AI will not use any non-aggregated non-deidentified Customer Data to train, fine-tune, or otherwise improve any generative or machine learning models.
  train_genai:
    stance: conditional
    text: Prana AI will not use any non-aggregated non-deidentified Customer Data to train, fine-tune, or otherwise improve any generative or machine learning models.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Prana Health
provenance_date: '2026-11-10'
provider_name: Prana Health
provider_slug: pranadoc-com
slug: pranadoc-com-ai-preferences
source_date: '2026-11-10'
source_filename: pranadoc-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.pranadoc.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Prana Health\naid: pranadoc-com\nurl: https://www.pranadoc.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: Prana AI will not use any non-aggregated non-deidentified Customer Data to train, fine-tune, or otherwise\n    improve any generative or machine learning models.\ntrain_genai:\n  stance: conditional\n  text: Prana AI will not use any non-aggregated non-deidentified Customer Data to train, fine-tune, or otherwise\n    improve any generative or machine learning models.\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n\
  \  stance: prohibited\n  text: Use any robot, spider, scraper, data mining tool, data gathering or extraction tool, or any other automated\n    means, to access, collect, copy or record the Services\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.pranadoc.com/llms.txt\n  x-probed: https://pranadoc.com\n"
source_yaml_url: https://artifacts.apis.io/pranadoc-com/ai-preferences/pranadoc-com-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_actions
summary_line: 3 quoted statements, read from Prana Health's own page on 2026-11-10.
synthetic: false
tags:
- Company
---
