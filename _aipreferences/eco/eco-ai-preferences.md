---
api_specs:
- filename: eco-quotes-v1-api-openapi.yml
  format: yaml
  label: Eco Quotes V1 API
  slug: eco-quotes-v1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eco/openapi/eco-quotes-v1-api-openapi.yml
- filename: eco-quotes-v2-api-openapi.yml
  format: yaml
  label: Eco Quotes V2 API
  slug: eco-quotes-v2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eco/openapi/eco-quotes-v2-api-openapi.yml
- filename: eco-quotes-v3-api-openapi.yml
  format: yaml
  label: Eco Quotes V3 API
  slug: eco-quotes-v3-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eco/openapi/eco-quotes-v3-api-openapi.yml
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: conditional
    text: scrape, crawl, harvest, or index the Site by automated means other than to the extent expressly permitted by the Site’s robots.txt file
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: except for personal, non-commercial query-time use of generally available AI assistants to read the Site
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://eco.com/llms.txt
    x-probed: https://www.eco.com
  train_ai:
    stance: prohibited
    text: use the Site or the Documentation to train, fine-tune, evaluate, or otherwise develop any machine learning or artificial intelligence model
  train_genai:
    stance: prohibited
    text: use the Site or the Documentation to train, fine-tune, evaluate, or otherwise develop any machine learning or artificial intelligence model
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Eco
provenance_date: '2026-11-09'
provider_name: Eco
provider_slug: eco
slug: eco-ai-preferences
source_date: '2026-11-09'
source_filename: eco-ai-preferences.yml
source_heading: AI Preferences
source_page: https://eco.com/tos
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Eco\naid: eco\nurl: https://eco.com/tos\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: use the Site or the Documentation to train, fine-tune, evaluate, or otherwise develop any machine learning\n    or artificial intelligence model\ntrain_genai:\n  stance: prohibited\n  text: use the Site or the Documentation to train, fine-tune, evaluate, or otherwise develop any machine learning\n    or artificial intelligence model\nai_use:\n  stance: conditional\n  text: except for personal, non-commercial query-time use of generally available AI assistants to read the Site\nagent_onboarding:\n  stance:\
  \ unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: scrape, crawl, harvest, or index the Site by automated means other than to the extent expressly permitted\n    by the Site’s robots.txt file\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://eco.com/llms.txt\n  x-probed: https://www.eco.com\n"
source_yaml_url: https://artifacts.apis.io/eco/ai-preferences/eco-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
- agent_actions
summary_line: 4 quoted statements, read from Eco's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Stablecoins
- Cryptocurrency
- Payments
- Blockchain
- Cross-Chain
- DeFi
- Web3
- Infrastructure
- Financial Services
---
