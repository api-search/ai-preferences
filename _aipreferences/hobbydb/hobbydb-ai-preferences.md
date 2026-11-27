---
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use robots, spiders, scripts, service, software or any manual or automatic device, tool, or process designed to data mine or scrape the Content, data or information from the Services
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: prohibited
    text: including any use of the Content for training, fine tuning, or grounding the machine learning or AI system or as part of retrieval-augmented generation
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: null
    x-probed: https://hobbydb.com
  train_ai:
    stance: prohibited
    text: Unless you have a license issued by hobbyDB, you may not use any of the Site's content to train any artificial intelligence, machine learning, large language models, or other similar networks, algorithms or systems.
  train_genai:
    stance: prohibited
    text: Use the Content for the development of any software program, model, algorithm, or generative AI tool, including, but not limited to, training or using the Content in connection with the development or operation of a machine learning or artificial intelligence (AI) system
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: hobbyDB
provenance_date: '2026-11-09'
provider_name: hobbyDB
provider_slug: hobbydb
slug: hobbydb-ai-preferences
source_date: '2026-11-09'
source_filename: hobbydb-ai-preferences.yml
source_heading: AI Preferences
source_page: https://help.hobbydb.com/support/solutions/articles/36000264473-terms-conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: hobbyDB\naid: hobbydb\nurl: https://help.hobbydb.com/support/solutions/articles/36000264473-terms-conditions\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Unless you have a license issued by hobbyDB, you may not use any of the Site's content to train any artificial\n    intelligence, machine learning, large language models, or other similar networks, algorithms or systems.\ntrain_genai:\n  stance: prohibited\n  text: Use the Content for the development of any software program, model, algorithm, or generative AI tool, including,\n    but not limited to, training or using the Content in\
  \ connection with the development or operation of a machine\n    learning or artificial intelligence (AI) system\nai_use:\n  stance: prohibited\n  text: including any use of the Content for training, fine tuning, or grounding the machine learning or AI system\n    or as part of retrieval-augmented generation\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use robots, spiders, scripts, service, software or any manual or automatic device, tool, or process designed\n    to data mine or scrape the Content, data or information from the Services\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://hobbydb.com\n"
source_yaml_url: https://artifacts.apis.io/hobbydb/ai-preferences/hobbydb-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
- agent_actions
summary_line: 4 quoted statements, read from hobbyDB's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Collectibles
- Marketplace
- Database
- Collection
- E-Commerce
- Auctions
- Community
---
