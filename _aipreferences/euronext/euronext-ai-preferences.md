---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use of any Web browsers (other than generally available third-party browsers), engines, software, spiders, robots, avatars, agents, tools or other devices or mechanisms to navigate, search or determine the Euronext Website is strictly prohibited.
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
    x-probed: https://www.euronext.com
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
name: Euronext
provenance_date: '2026-11-09'
provider_name: Euronext
provider_slug: euronext
slug: euronext-ai-preferences
source_date: '2026-11-09'
source_filename: euronext-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.euronext.com/en/terms-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Euronext\naid: euronext\nurl: https://www.euronext.com/en/terms-use\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use of any Web browsers (other than generally available third-party browsers), engines, software, spiders,\n    robots, avatars, agents, tools or other devices or mechanisms to navigate, search or determine the Euronext\n    Website is strictly prohibited.\nagent_purchases:\n  stance:\
  \ unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.euronext.com\n"
source_yaml_url: https://artifacts.apis.io/euronext/ai-preferences/euronext-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Euronext's own page on 2026-11-09.
synthetic: false
tags:
- Finance
- Market Data
- Stocks
- Exchange
- Real-Time
- Historical Data
- Indices
- Reference Data
- Derivatives
- Regulatory Reporting
---
