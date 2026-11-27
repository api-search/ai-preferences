---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Do not employ any type of bots for the use of scrolling, showing multiple screens, or other activities that might disrupt online communication.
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
    aipref_header: null
    content_signals: null
    llms_txt_url: null
    x-probed: https://www.qlikview.com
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
name: Qlik
provenance_date: '2026-11-10'
provider_name: Qlik
provider_slug: qlikview-com
slug: qlikview-com-ai-preferences
source_date: '2026-11-10'
source_filename: qlikview-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.qlik.com/us/legal/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Qlik\naid: qlikview-com\nurl: https://www.qlik.com/us/legal/terms-of-use\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Do not employ any type of bots for the use of scrolling, showing multiple screens, or other activities that\n    might disrupt online communication.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: null\n  content_signals: null\n  ai_txt_url: null\n\
  \  llms_txt_url: null\n  x-probed: https://www.qlikview.com\n"
source_yaml_url: https://artifacts.apis.io/qlikview-com/ai-preferences/qlikview-com-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Qlik's own page on 2026-11-10.
synthetic: false
tags:
- Analytics
- Business Intelligence
- Data Integration
- Cloud Analytics
- Enterprise Software
---
