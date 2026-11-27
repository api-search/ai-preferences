---
api_specs:
- filename: re-max-canada-blog-wp-json-index.json
  format: json
  label: RE/MAX Canada Website (WordPress REST)
  slug: blog-remax-ca-website-wordpress-rest
  spec_type: OpenAPI
  url: https://artifacts.apis.io/re-max-canada/openapi/re-max-canada-blog-wp-json-index.json
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: utiliser des moyens électroniques, automatisés ou à haut volume (notamment des robots d’exploration ou autres, des scripts ou d’autres dispositifs automatisés) pour accéder aux services ou surveiller ou copier nos pages Web ou leur contenu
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
    llms_txt_url: https://www.remax.ca/llms.txt
    x-probed: https://www.remax.ca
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
name: RE/MAX Canada
provenance_date: '2026-11-10'
provider_name: RE/MAX Canada
provider_slug: re-max-canada
slug: re-max-canada-ai-preferences
source_date: '2026-11-10'
source_filename: re-max-canada-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.remax.ca/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: RE/MAX Canada\naid: re-max-canada\nurl: https://www.remax.ca/terms-of-use\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: utiliser des moyens électroniques, automatisés ou à haut volume (notamment des robots d’exploration ou autres,\n    des scripts ou d’autres dispositifs automatisés) pour accéder aux services ou surveiller ou copier nos pages\n    Web ou leur contenu\nagent_purchases:\n\
  \  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.remax.ca/llms.txt\n  x-probed: https://www.remax.ca\n"
source_yaml_url: https://artifacts.apis.io/re-max-canada/ai-preferences/re-max-canada-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from RE/MAX Canada's own page on 2026-11-10.
synthetic: false
tags:
- Real Estate
- Canada
- Brokerage
- Property Listings
- MLS
- RESO
- IDX
- PropTech
- Land Registry
- Valuation
- Rentals
- Franchising
---
