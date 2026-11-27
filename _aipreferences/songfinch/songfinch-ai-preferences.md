---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: You agree not to use or launch any automated system, including without limitation, "robots," "spiders," or similar technological devices or programs, that access the Website in a manner that sends more request messages to the Songfinch servers in a given period of time than a human can reasonably produce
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
    llms_txt_url: null
    x-probed: https://www.songfinch.com
  train_ai:
    stance: prohibited
    text: may not be used, copied, reproduced, distributed, transmitted, broadcast, displayed, sold, licensed, or otherwise exploited for any purpose whatsoever without the prior written consent of Songfinch
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Songfinch
provenance_date: '2026-11-10'
provider_name: Songfinch
provider_slug: songfinch
slug: songfinch-ai-preferences
source_date: '2026-11-10'
source_filename: songfinch-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.songfinch.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Songfinch\naid: songfinch\nurl: https://www.songfinch.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: may not be used, copied, reproduced, distributed, transmitted, broadcast, displayed, sold, licensed, or\n    otherwise exploited for any purpose whatsoever without the prior written consent of Songfinch\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: You agree not to use or launch any automated system, including without limitation, \"\
  robots,\" \"spiders,\"\n    or similar technological devices or programs, that access the Website in a manner that sends more request messages\n    to the Songfinch servers in a given period of time than a human can reasonably produce\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.songfinch.com\n"
source_yaml_url: https://artifacts.apis.io/songfinch/ai-preferences/songfinch-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Songfinch's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Music
- Marketplace
- E-Commerce
- Gifting
- Consumer
- Entertainment
- Creator Economy
- Personalization
---
