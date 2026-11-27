---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You agree that you will not use any robot, spider, scraper, or other automated means to access the Website, Wink by Kindara, or the App for any purpose without our express written permission
  agent_onboarding:
    stance: prohibited
    text: To create and maintain a user account, you must be a human. Accounts created and/or maintained by bots or other non-human entities are prohibited.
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
    x-probed: https://kindara.com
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
name: Kindara
provenance_date: '2026-11-09'
provider_name: Kindara
provider_slug: kindara
slug: kindara-ai-preferences
source_date: '2026-11-09'
source_filename: kindara-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.kindara.com/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Kindara\naid: kindara\nurl: https://www.kindara.com/terms-of-use\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: To create and maintain a user account, you must be a human. Accounts created and/or maintained by bots or\n    other non-human entities are prohibited.\nagent_actions:\n  stance: prohibited\n  text: You agree that you will not use any robot, spider, scraper, or other automated means to access the Website,\n    Wink\
  \ by Kindara, or the App for any purpose without our express written permission\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://kindara.com\n"
source_yaml_url: https://artifacts.apis.io/kindara/ai-preferences/kindara-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
summary_line: 2 quoted statements, read from Kindara's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Fertility
- Femtech
- Reproductive Health
- Women's Health
- Menstrual Cycle Tracking
- Health
- Mobile App
---
