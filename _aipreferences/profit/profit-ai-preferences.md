---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: engaging in any data mining, data harvesting, data extracting or any other similar activity in relation to this Website
  agent_onboarding:
    stance: prohibited
    text: Accounts registered by bots or any other automated methods are not permitted and will be banned according to this agreement.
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
    x-probed: https://profit.com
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
name: Profit.com
provenance_date: '2026-11-10'
provider_name: Profit.com
provider_slug: profit
slug: profit-ai-preferences
source_date: '2026-11-10'
source_filename: profit-ai-preferences.yml
source_heading: AI Preferences
source_page: https://profit.com/resources/terms-conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Profit.com\naid: profit\nurl: https://profit.com/resources/terms-conditions\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: Accounts registered by bots or any other automated methods are not permitted and will be banned according\n    to this agreement.\nagent_actions:\n  stance: prohibited\n  text: engaging in any data mining, data harvesting, data extracting or any other similar activity in relation\n    to this Website\nagent_purchases:\n  stance:\
  \ unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://profit.com\n"
source_yaml_url: https://artifacts.apis.io/profit/ai-preferences/profit-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
summary_line: 2 quoted statements, read from Profit.com's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Finance
- Analytics
- Software-as-a-Service
---
