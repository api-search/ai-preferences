---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: using manual or automated software or other means to scrape, crawl, spider, or similarly access or copy any portion of the Platform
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
    x-probed: https://jump.com
  train_ai:
    stance: prohibited
    text: use any portion of the Platform to train or otherwise include in large language models, artificial intelligence technologies, or other machine learning tools, products, services, or features
  train_genai:
    stance: prohibited
    text: use any portion of the Platform to train or otherwise include in large language models, artificial intelligence technologies, or other machine learning tools, products, services, or features
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Jump
provenance_date: '2026-11-09'
provider_name: Jump
provider_slug: jump
slug: jump-ai-preferences
source_date: '2026-11-09'
source_filename: jump-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.jump.com/legal/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Jump\naid: jump\nurl: https://www.jump.com/legal/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: use any portion of the Platform to train or otherwise include in large language models, artificial intelligence\n    technologies, or other machine learning tools, products, services, or features\ntrain_genai:\n  stance: prohibited\n  text: use any portion of the Platform to train or otherwise include in large language models, artificial intelligence\n    technologies, or other machine learning tools, products, services, or features\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n\
  \  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: using manual or automated software or other means to scrape, crawl, spider, or similarly access or copy\n    any portion of the Platform\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://jump.com\n"
source_yaml_url: https://artifacts.apis.io/jump/ai-preferences/jump-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_actions
summary_line: 3 quoted statements, read from Jump's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Sports
- Ticketing
- Fan Experience
- Event
- Marketing
- Loyalty
- Artificial Intelligence
---
