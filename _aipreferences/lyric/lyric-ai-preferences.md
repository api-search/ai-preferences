---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You agree that you will not use any robot, spider, scraper or other automated means to access the Website for any purpose without our express written permission.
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
    llms_txt_url: https://lyric.tech/llms.txt
    x-probed: https://lyric.tech
  train_ai:
    stance: prohibited
    text: any use of the Website, the Services or the Content (or any data or output derived from them) to develop, train, fine-tune, or improve any artificial intelligence or machine learning model, or for any other text- or data-mining purpose, in each case without Lyric's express written consent.
  train_genai:
    stance: prohibited
    text: to develop, train, fine-tune, or improve any artificial intelligence or machine learning model
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Lyric
provenance_date: '2026-11-10'
provider_name: Lyric
provider_slug: lyric
slug: lyric-ai-preferences
source_date: '2026-11-10'
source_filename: lyric-ai-preferences.yml
source_heading: AI Preferences
source_page: https://lyric.tech/legal/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Lyric\naid: lyric\nurl: https://lyric.tech/legal/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: any use of the Website, the Services or the Content (or any data or output derived from them) to develop,\n    train, fine-tune, or improve any artificial intelligence or machine learning model, or for any other text- or\n    data-mining purpose, in each case without Lyric's express written consent.\ntrain_genai:\n  stance: prohibited\n  text: to develop, train, fine-tune, or improve any artificial intelligence or machine learning model\nai_use:\n  stance: unstated\n  text:\
  \ null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: You agree that you will not use any robot, spider, scraper or other automated means to access the Website\n    for any purpose without our express written permission.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://lyric.tech/llms.txt\n  x-probed: https://lyric.tech\n"
source_yaml_url: https://artifacts.apis.io/lyric/ai-preferences/lyric-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_actions
summary_line: 3 quoted statements, read from Lyric's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Supply Chain
- Logistics
- Artificial Intelligence
- Optimization
- Forecasting
- Enterprise Software
---
