---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You will not access, use, or copy any portion of the Services, including any of its content, through the use of indexing agents, spiders, scrapers, bots, web crawlers, or other automated devices or mechanisms.
  agent_onboarding:
    stance: prohibited
    text: You will not create multiple User Accounts or create any User Accounts by automated means or under false pretenses
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: null
    content_signals: null
    llms_txt_url: null
    x-probed: https://playbite.com
  train_ai:
    stance: prohibited
    text: You will not use the Services to develop, train, or improve any AI or machine learning models.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Playbite
provenance_date: '2026-11-10'
provider_name: Playbite
provider_slug: playbite
slug: playbite-ai-preferences
source_date: '2026-11-10'
source_filename: playbite-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.playbitegames.com/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Playbite\naid: playbite\nurl: https://www.playbitegames.com/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: You will not use the Services to develop, train, or improve any AI or machine learning models.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: You will not create multiple User Accounts or create any User Accounts by automated means or under false\n    pretenses\nagent_actions:\n  stance: prohibited\n  text: You will not access, use, or copy any portion of the Services, including\
  \ any of its content, through the\n    use of indexing agents, spiders, scrapers, bots, web crawlers, or other automated devices or mechanisms.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: null\n  content_signals: null\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://playbite.com\n"
source_yaml_url: https://artifacts.apis.io/playbite/ai-preferences/playbite-ai-preferences.yml
stated_fields:
- train_ai
- agent_onboarding
- agent_actions
summary_line: 3 quoted statements, read from Playbite's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Gaming
- Mobile Games
- Casual Games
- Mobile App
- Rewards
- Entertainment
- Consumer
---
