---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: you will not access the Services through automated or non-human means, whether through a bot, script or otherwise;
  agent_onboarding:
    stance: prohibited
    text: Make any unauthorized use of the Services, including collecting usernames and/or email addresses of users by electronic or other means for the purpose of sending unsolicited email, or creating user accounts by automated means or under false pretenses.
  agent_purchases:
    stance: prohibited
    text: Use a buying agent or purchasing agent to make purchases on the Services.
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.summation.com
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
name: Summation
provenance_date: '2026-11-10'
provider_name: Summation
provider_slug: summation
slug: summation-ai-preferences
source_date: '2026-11-10'
source_filename: summation-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.summation.com/legals/terms-conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Summation\naid: summation\nurl: https://www.summation.com/legals/terms-conditions\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: Make any unauthorized use of the Services, including collecting usernames and/or email addresses of users\n    by electronic or other means for the purpose of sending unsolicited email, or creating user accounts by automated\n    means or under false pretenses.\nagent_actions:\n  stance: prohibited\n  text: you will\
  \ not access the Services through automated or non-human means, whether through a bot, script or\n    otherwise;\nagent_purchases:\n  stance: prohibited\n  text: Use a buying agent or purchasing agent to make purchases on the Services.\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.summation.com\n"
source_yaml_url: https://artifacts.apis.io/summation/ai-preferences/summation-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
- agent_purchases
summary_line: 3 quoted statements, read from Summation's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- AI Agents
- Analytics
- Finance
- Business Intelligence
- Data
- Enterprise Software
- Reporting
---
