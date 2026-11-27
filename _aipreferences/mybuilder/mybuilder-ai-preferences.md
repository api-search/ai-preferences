---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: to scrape, harvest, or download data from the MyBuilder Platform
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
    x-probed: https://www.mybuilder.com
  train_ai:
    stance: prohibited
    text: use any data from the MyBuilder Platform for the development of any software programme (including but not limited to training a machine learning or artificial intelligence system)
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: MyBuilder
provenance_date: '2026-11-10'
provider_name: MyBuilder
provider_slug: mybuilder
slug: mybuilder-ai-preferences
source_date: '2026-11-10'
source_filename: mybuilder-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.mybuilder.com/terms-conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: MyBuilder\naid: mybuilder\nurl: https://www.mybuilder.com/terms-conditions\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: prohibited\n  text: use any data from the MyBuilder Platform for the development of any software programme (including but not\n    limited to training a machine learning or artificial intelligence system)\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: to scrape, harvest, or download data from the MyBuilder Platform\nagent_purchases:\n\
  \  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.mybuilder.com\n"
source_yaml_url: https://artifacts.apis.io/mybuilder/ai-preferences/mybuilder-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from MyBuilder's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Home Services
- Marketplace
- Tradespeople
- Home Improvement
- Local Services
- United Kingdom
- Consumer
---
