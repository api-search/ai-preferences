---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use any automated system including but not limited to robots, spiders, offline readers, or scrapers to access the Platform for any purpose without NCX's prior written approval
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
    x-probed: https://ncx.com
  train_ai:
    stance: allowed
    text: 'Model Training : To train, test, and improve machine learning models, algorithms, and artificial intelligence systems'
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: NCX
provenance_date: '2026-11-10'
provider_name: NCX
provider_slug: ncx
slug: ncx-ai-preferences
source_date: '2026-11-10'
source_filename: ncx-ai-preferences.yml
source_heading: AI Preferences
source_page: https://ncx.com/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: NCX\naid: ncx\nurl: https://ncx.com/terms/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: allowed\n  text: 'Model Training : To train, test, and improve machine learning models, algorithms, and artificial intelligence\n    systems'\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use any automated system including but not limited to robots, spiders, offline readers, or scrapers to access\n    the Platform for any purpose without NCX's prior written approval\nagent_purchases:\n\
  \  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://ncx.com\n"
source_yaml_url: https://artifacts.apis.io/ncx/ai-preferences/ncx-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from NCX's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Forestry
- Carbon
- Land
- Sustainability
- Climate
- Natural Capital
- Geospatial
---
