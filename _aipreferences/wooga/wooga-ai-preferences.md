---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use any data mining, robots, or other data-gathering or extraction methods intended to scrape or extract data from our Services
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
    llms_txt_url: https://cdn.prod.website-files.com/5eba64f02efe5d4548413f86/685d2201ad9fdd4ac1101f63_llm.txt
    x-probed: https://www.wooga.com
  train_ai:
    stance: prohibited
    text: use the Services, or any data published by, or contained in, or accessible via, or in relation to, the Services for the purposes of developing, training, fine-tuning, or validating any AI system or model
  train_genai:
    stance: prohibited
    text: use the Services, or any data published by, or contained in, or accessible via, or in relation to, the Services for the purposes of developing, training, fine-tuning, or validating any AI system or model
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Wooga
provenance_date: '2026-11-10'
provider_name: Wooga
provider_slug: wooga
slug: wooga-ai-preferences
source_date: '2026-11-10'
source_filename: wooga-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.wooga.com/legal/en-terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Wooga\naid: wooga\nurl: https://www.wooga.com/legal/en-terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: prohibited\n  text: use the Services, or any data published by, or contained in, or accessible via, or in relation to, the Services\n    for the purposes of developing, training, fine-tuning, or validating any AI system or model\ntrain_genai:\n  stance: prohibited\n  text: use the Services, or any data published by, or contained in, or accessible via, or in relation to, the Services\n    for the purposes of developing, training, fine-tuning, or validating any AI system\
  \ or model\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use any data mining, robots, or other data-gathering or extraction methods intended to scrape or extract\n    data from our Services\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://cdn.prod.website-files.com/5eba64f02efe5d4548413f86/685d2201ad9fdd4ac1101f63_llm.txt\n  x-probed: https://www.wooga.com\n"
source_yaml_url: https://artifacts.apis.io/wooga/ai-preferences/wooga-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_actions
summary_line: 3 quoted statements, read from Wooga's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Gaming
- Mobile Games
- Casual Games
- Game Development
- Entertainment
---
