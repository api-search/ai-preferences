---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Utilizing automated systems—including scripts, bots, or data mining tools—to access or interact with the Services.
  agent_onboarding:
    stance: prohibited
    text: You will not access the Services through automated or non-human means, such as bots or scripts, except as may result from standard search engine or Internet browser usage.
  agent_purchases:
    stance: prohibited
    text: Using a third-party purchasing agent or service to conduct transactions on the Services.
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.firsty.app/llms.txt
    x-probed: https://firsty.app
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
name: Firsty
provenance_date: '2026-11-09'
provider_name: Firsty
provider_slug: firsty
slug: firsty-ai-preferences
source_date: '2026-11-09'
source_filename: firsty-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.firsty.app/terms-conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Firsty\naid: firsty\nurl: https://www.firsty.app/terms-conditions\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: You will not access the Services through automated or non-human means, such as bots or scripts, except as\n    may result from standard search engine or Internet browser usage.\nagent_actions:\n  stance: prohibited\n  text: Utilizing automated systems—including scripts, bots, or data mining tools—to access or interact with the\n   \
  \ Services.\nagent_purchases:\n  stance: prohibited\n  text: Using a third-party purchasing agent or service to conduct transactions on the Services.\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.firsty.app/llms.txt\n  x-probed: https://firsty.app\n"
source_yaml_url: https://artifacts.apis.io/firsty/ai-preferences/firsty-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
- agent_purchases
summary_line: 3 quoted statements, read from Firsty's own page on 2026-11-09.
synthetic: false
tags:
- Company
- eSIM
- Mobile
- Connectivity
- Telecommunications
- Travel
- Roaming
- Data
- Consumer
---
