---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use any robot, spider, other automatic device, or manual process to monitor or copy Rupifi Portal, in whole or in part, without prior written permission of Rupifi
  agent_onboarding:
    stance: prohibited
    text: You are a human being and not a bot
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
    x-probed: https://www.rupifi.com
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
name: Rupifi
provenance_date: '2026-11-10'
provider_name: Rupifi
provider_slug: rupifi
slug: rupifi-ai-preferences
source_date: '2026-11-10'
source_filename: rupifi-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.rupifi.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Rupifi\naid: rupifi\nurl: https://www.rupifi.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: You are a human being and not a bot\nagent_actions:\n  stance: prohibited\n  text: use any robot, spider, other automatic device, or manual process to monitor or copy Rupifi Portal, in whole\n    or in part, without prior written permission of Rupifi\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header:\
  \ null\n  content_signals: null\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.rupifi.com\n"
source_yaml_url: https://artifacts.apis.io/rupifi/ai-preferences/rupifi-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
summary_line: 2 quoted statements, read from Rupifi's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Fintech
- Buy Now Pay Later
- Embedded Finance
- B2B Payments
- Lending
- India
---
