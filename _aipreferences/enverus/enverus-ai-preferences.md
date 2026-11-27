---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use any robot, spider, scraper or other automated means to access the Site.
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
    llms_txt_url: https://www.enverus.com/llms.txt
    x-probed: https://www.enverus.com
  train_ai:
    stance: prohibited
    text: Use the Products, Services, Proprietary Data, or any Enverus API to compete with Enverus or build, develop, or provide any third parties or Customer personnel that are not Users with any software, code, scripts, models, training data
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Enverus
provenance_date: '2026-11-09'
provider_name: Enverus
provider_slug: enverus
slug: enverus-ai-preferences
source_date: '2026-11-09'
source_filename: enverus-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.enverus.com/terms-conditions/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Enverus\naid: enverus\nurl: https://www.enverus.com/terms-conditions/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Use the Products, Services, Proprietary Data, or any Enverus API to compete with Enverus or build, develop,\n    or provide any third parties or Customer personnel that are not Users with any software, code, scripts, models,\n    training data\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use any robot, spider, scraper or other\
  \ automated means to access the Site.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: null\n  content_signals: null\n  ai_txt_url: null\n  llms_txt_url: https://www.enverus.com/llms.txt\n  x-probed: https://www.enverus.com\n"
source_yaml_url: https://artifacts.apis.io/enverus/ai-preferences/enverus-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Enverus's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Energy
- Oil and Gas
- Energy Data
- Analytics
- Market Intelligence
- Well Data
- Software-as-a-Service
- Direct Access
- Trading and Risk
- Data
- Geospatial
- Developer API
- Production Data
- Energy Intelligence
---
