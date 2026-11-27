---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use any robot, spider or any other automatic device or manual process to monitor, copy or extract any web pages or any Content on this Website, without the prior written consent of Stockland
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
    x-probed: https://www.stockland.com.au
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
name: Stockland
provenance_date: '2026-11-10'
provider_name: Stockland
provider_slug: stockland
slug: stockland-ai-preferences
source_date: '2026-11-10'
source_filename: stockland-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.stockland.com.au/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Stockland\naid: stockland\nurl: https://www.stockland.com.au/terms-of-use\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use any robot, spider or any other automatic device or manual process to monitor, copy or extract any web\n    pages or any Content on this Website, without the prior written consent of Stockland\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header:\
  \ false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.stockland.com.au\n"
source_yaml_url: https://artifacts.apis.io/stockland/ai-preferences/stockland-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Stockland's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Real Estate
- Property Development
- Retail
- Logistics
- Residential
- Australia
---
