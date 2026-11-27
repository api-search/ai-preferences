---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: We do not permit bots, crawlers, scrapers or other automated means to access or collect data or other content from or otherwise interact with our Services.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: we may use AI tools which take into account your query details, gameplay information and/or your personal data to offer you the most appropriate support experience.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://king.com
  train_ai:
    stance: unstated
    text: null
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: King
provenance_date: '2026-11-09'
provider_name: King
provider_slug: king-com
slug: king-com-ai-preferences
source_date: '2026-11-09'
source_filename: king-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.king.com/termsAndConditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: King\naid: king-com\nurl: https://www.king.com/termsAndConditions\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: we may use AI tools which take into account your query details, gameplay information and/or your personal\n    data to offer you the most appropriate support experience.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: We do not permit bots, crawlers, scrapers or other automated means to access or collect data or other\
  \ content\n    from or otherwise interact with our Services.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://king.com\n"
source_yaml_url: https://artifacts.apis.io/king-com/ai-preferences/king-com-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from King's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Gaming
- Casual Games
- Mobile
- Online
---
