---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use any deep link, page scrape, scraper, spider, robot, crawler, indexer, AI agent, data-mining tool, automated script, or other automated means to access, copy, acquire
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
    x-probed: https://www.matterport.com
  train_ai:
    stance: prohibited
    text: developing, training, validating, benchmarking, fine-tuning, or improving any artificial intelligence, machine learning, computer vision, generative AI, or similar technology
  train_genai:
    stance: prohibited
    text: developing, training, validating, benchmarking, fine-tuning, or improving any artificial intelligence, machine learning, computer vision, generative AI, or similar technology
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: MatterPort
provenance_date: '2026-11-10'
provider_name: MatterPort
provider_slug: matterport
slug: matterport-ai-preferences
source_date: '2026-11-10'
source_filename: matterport-ai-preferences.yml
source_heading: AI Preferences
source_page: https://matterport.com/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: MatterPort\naid: matterport\nurl: https://matterport.com/terms-of-use\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: developing, training, validating, benchmarking, fine-tuning, or improving any artificial intelligence, machine\n    learning, computer vision, generative AI, or similar technology\ntrain_genai:\n  stance: prohibited\n  text: developing, training, validating, benchmarking, fine-tuning, or improving any artificial intelligence, machine\n    learning, computer vision, generative AI, or similar technology\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance:\
  \ unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use any deep link, page scrape, scraper, spider, robot, crawler, indexer, AI agent, data-mining tool, automated\n    script, or other automated means to access, copy, acquire\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.matterport.com\n"
source_yaml_url: https://artifacts.apis.io/matterport/ai-preferences/matterport-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_actions
summary_line: 3 quoted statements, read from MatterPort's own page on 2026-11-10.
synthetic: false
tags:
- Company
- 3D
- Digital Twin
- Spatial Data
- Real Estate
- Construction
- GraphQL
- SDK
- Computer Vision
- Property Intelligence
---
