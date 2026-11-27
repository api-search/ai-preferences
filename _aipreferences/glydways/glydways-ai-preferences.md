---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use any data mining, robots or similar data gathering or extraction methods designed to scrape or extract data from our Services;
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
    x-probed: https://www.glydways.com
  train_ai:
    stance: prohibited
    text: Use the Services to train, fine-tune, or create a data set for training or fine-tuning any artificial intelligence or machine learning tool or service;
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Glydways
provenance_date: '2026-11-09'
provider_name: Glydways
provider_slug: glydways
slug: glydways-ai-preferences
source_date: '2026-11-09'
source_filename: glydways-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.glydways.com/terms-and-conditions/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Glydways\naid: glydways\nurl: https://www.glydways.com/terms-and-conditions/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Use the Services to train, fine-tune, or create a data set for training or fine-tuning any artificial intelligence\n    or machine learning tool or service;\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use any data mining, robots or similar data gathering or extraction methods designed to scrape or extract\n    data from\
  \ our Services;\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.glydways.com\n"
source_yaml_url: https://artifacts.apis.io/glydways/ai-preferences/glydways-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Glydways's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Transportation
- Urban Mobility
- Autonomous Vehicles
- Transit
- Infrastructure
- Mobility
---
