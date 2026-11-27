---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: conduct any systematic or automated data collection activities (including without limitation scraping, data mining, data extraction and data harvesting) on or in relation to the Service or the Content.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: prohibited
    text: process the Content using artificial intelligence or machine learning, including to summarize, reword, or paraphrase the Content.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: https://www.theblock.co/llms.txt
    x-probed: https://www.theblock.co
  train_ai:
    stance: prohibited
    text: train artificial intelligence or machine learning using the Content
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: The Block
provenance_date: '2026-11-10'
provider_name: The Block
provider_slug: the-block
slug: the-block-ai-preferences
source_date: '2026-11-10'
source_filename: the-block-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.theblock.co/terms-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: The Block\naid: the-block\nurl: https://www.theblock.co/terms-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: train artificial intelligence or machine learning using the Content\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: prohibited\n  text: process the Content using artificial intelligence or machine learning, including to summarize, reword, or\n    paraphrase the Content.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: conduct any systematic or automated data collection activities (including without limitation\
  \ scraping, data\n    mining, data extraction and data harvesting) on or in relation to the Service or the Content.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://www.theblock.co/llms.txt\n  x-probed: https://www.theblock.co\n"
source_yaml_url: https://artifacts.apis.io/the-block/ai-preferences/the-block-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from The Block's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Cryptocurrency
- Digital Assets
- News
- Market Data
- Research
- Web3
- Blockchain
- Financial Data
- Media
---
