---
api_specs:
- filename: polygonscan-polygonscan-api-api-openapi.yml
  format: yaml
  label: PolygonScan PolygonScan API
  slug: polygonscan-polygonscan-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polygonscan/openapi/polygonscan-polygonscan-api-api-openapi.yml
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use any robot, spider, crawler, scraper or other automated means or interface not provided by us to access our Services or to extract data
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: prohibited
    text: You may not use PolygonScan data whether accessed directly or indirectly for any AI, machine learning, automated data collection, or dataset creation purposes, including model training, testing, distribution, or commercial use, unless you have prior written permission from PolygonScan.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: https://polygonscan.com/llms.txt
    x-probed: https://polygonscan.com
  train_ai:
    stance: prohibited
    text: You may not use PolygonScan data whether accessed directly or indirectly for any AI, machine learning, automated data collection, or dataset creation purposes, including model training, testing, distribution, or commercial use, unless you have prior written permission from PolygonScan.
  train_genai:
    stance: prohibited
    text: You may not use PolygonScan data whether accessed directly or indirectly for any AI, machine learning, automated data collection, or dataset creation purposes, including model training, testing, distribution, or commercial use, unless you have prior written permission from PolygonScan.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: PolygonScan
provenance_date: '2026-11-10'
provider_name: PolygonScan
provider_slug: polygonscan
slug: polygonscan-ai-preferences
source_date: '2026-11-10'
source_filename: polygonscan-ai-preferences.yml
source_heading: AI Preferences
source_page: https://polygonscan.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: PolygonScan\naid: polygonscan\nurl: https://polygonscan.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  sources:\n  - https://polygonscan.com/apiterms\n  - https://polygonscan.com/terms\ntrain_ai:\n  stance: prohibited\n  text: You may not use PolygonScan data whether accessed directly or indirectly for any AI, machine learning, automated\n    data collection, or dataset creation purposes, including model training, testing, distribution, or commercial\n    use, unless you have prior written permission from PolygonScan.\ntrain_genai:\n  stance: prohibited\n  text: You may not use PolygonScan data whether accessed directly\
  \ or indirectly for any AI, machine learning, automated\n    data collection, or dataset creation purposes, including model training, testing, distribution, or commercial\n    use, unless you have prior written permission from PolygonScan.\nai_use:\n  stance: prohibited\n  text: You may not use PolygonScan data whether accessed directly or indirectly for any AI, machine learning, automated\n    data collection, or dataset creation purposes, including model training, testing, distribution, or commercial\n    use, unless you have prior written permission from PolygonScan.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use any robot, spider, crawler, scraper or other automated means or interface not provided by us to access\n    our Services or to extract data\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://polygonscan.com/llms.txt\n\
  \  x-probed: https://polygonscan.com\n"
source_yaml_url: https://artifacts.apis.io/polygonscan/ai-preferences/polygonscan-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
- agent_actions
summary_line: 4 quoted statements, read from PolygonScan's own page on 2026-11-10.
synthetic: false
tags:
- Blockchain
- Polygon
- Explorer
- Web3
- EVM
- Smart Contracts
- DeFi
- Cryptocurrency
---
