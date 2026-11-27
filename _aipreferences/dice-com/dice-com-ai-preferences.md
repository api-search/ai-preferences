---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use any robot, spider, site search/retrieval application, or other manual or automatic device or process to retrieve, index, "data mine," or in any way reproduce or circumvent the navigational structure or presentation of the Site or its contents.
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
    ai_txt_url: https://www.dice.com/ai.txt
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.dice.com/llms.txt
    x-probed: https://www.dice.com
  train_ai:
    stance: prohibited
    text: Use the Site or any services or information contained therein or obtained therefrom, including any output of information derived from the Site or Dice to directly or indirectly create, train, test, or improve any machine learning, large language or artificial intelligence models
  train_genai:
    stance: prohibited
    text: create, train, test, or improve any machine learning, large language or artificial intelligence models or similar or competing products, service or technology
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Dice
provenance_date: '2026-11-09'
provider_name: Dice
provider_slug: dice-com
slug: dice-com-ai-preferences
source_date: '2026-11-09'
source_filename: dice-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.dice.com/about/terms-and-conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Dice\naid: dice-com\nurl: https://www.dice.com/about/terms-and-conditions\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Use the Site or any services or information contained therein or obtained therefrom, including any output\n    of information derived from the Site or Dice to directly or indirectly create, train, test, or improve any machine\n    learning, large language or artificial intelligence models\ntrain_genai:\n  stance: prohibited\n  text: create, train, test, or improve any machine learning, large language or artificial intelligence models or\n    similar or competing products,\
  \ service or technology\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use any robot, spider, site search/retrieval application, or other manual or automatic device or process\n    to retrieve, index, \"data mine,\" or in any way reproduce or circumvent the navigational structure or presentation\n    of the Site or its contents.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: https://www.dice.com/ai.txt\n  llms_txt_url: https://www.dice.com/llms.txt\n  x-probed: https://www.dice.com\n"
source_yaml_url: https://artifacts.apis.io/dice-com/ai-preferences/dice-com-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_actions
summary_line: 3 quoted statements, read from Dice's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Job
- Job Search
- Recruiting
- Careers
- Technology Talent
- MCP
---
