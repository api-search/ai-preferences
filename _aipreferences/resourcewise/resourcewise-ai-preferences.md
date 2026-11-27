---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: unstated
    text: null
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: prohibited
    text: upload, input, transmit or otherwise disclose any Data or Data Copies into any artificial intelligence (AI) systems, machine learning models, or automated processing tools
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.resourcewise.com
  train_ai:
    stance: prohibited
    text: upload, input, transmit or otherwise disclose any Data or Data Copies into any artificial intelligence (AI) systems, machine learning models, or automated processing tools
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: ResourceWise
provenance_date: '2026-11-10'
provider_name: ResourceWise
provider_slug: resourcewise
slug: resourcewise-ai-preferences
source_date: '2026-11-10'
source_filename: resourcewise-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.resourcewise.com/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: ResourceWise\naid: resourcewise\nurl: https://www.resourcewise.com/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: upload, input, transmit or otherwise disclose any Data or Data Copies into any artificial intelligence (AI)\n    systems, machine learning models, or automated processing tools\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: prohibited\n  text: upload, input, transmit or otherwise disclose any Data or Data Copies into any artificial intelligence (AI)\n    systems, machine learning models, or automated processing tools\nagent_onboarding:\n\
  \  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.resourcewise.com\n"
source_yaml_url: https://artifacts.apis.io/resourcewise/ai-preferences/resourcewise-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
summary_line: 2 quoted statements, read from ResourceWise's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Market Intelligence
- Commodities
- Data & Analytics
- Forest Products
- Pulp And Paper
- Chemicals
- Biofuels
- Pricing Data
- Sustainability
---
