---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Any bot, robot, scraper, spider, or other automated system, software, algorithm, code, process, tool, or methodology used to access, obtain, copy, or republish any data, Content, or information included on Our Site
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: prohibited
    text: Any automated techniques designed to analyse digital text or data in order to generate information or to develop or train AI models or systems.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.littlefreddie.com
  train_ai:
    stance: prohibited
    text: You may not use any part of Our Site or any data, Content, or information included on Our Site, for the purposes of developing or training AI models or systems.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Little Freddie
provenance_date: '2026-11-09'
provider_name: Little Freddie
provider_slug: little-freddie
slug: little-freddie-ai-preferences
source_date: '2026-11-09'
source_filename: little-freddie-ai-preferences.yml
source_heading: AI Preferences
source_page: https://littlefreddie.com/legal/terms-and-conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Little Freddie\naid: little-freddie\nurl: https://littlefreddie.com/legal/terms-and-conditions\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: You may not use any part of Our Site or any data, Content, or information included on Our Site, for the\n    purposes of developing or training AI models or systems.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: prohibited\n  text: Any automated techniques designed to analyse digital text or data in order to generate information or to\n    develop or train AI models or systems.\nagent_onboarding:\n  stance: unstated\n  text:\
  \ null\nagent_actions:\n  stance: prohibited\n  text: Any bot, robot, scraper, spider, or other automated system, software, algorithm, code, process, tool, or\n    methodology used to access, obtain, copy, or republish any data, Content, or information included on Our Site\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.littlefreddie.com\n"
source_yaml_url: https://artifacts.apis.io/little-freddie/ai-preferences/little-freddie-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Little Freddie's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Consumer
- Baby Food
- Organic Food
- Food and Beverage
- Consumer Packaged Goods
- Retail
- Parenting
---
