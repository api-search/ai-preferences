---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: (g) use any robot, spider, data scraping, or extraction tool or similar mechanism with respect to the Services
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: Plenful may receive, collect, access, use, store, transmit, analyze and/or process Service Data, Personal Data and Usage Data as necessary to provide the Services, including through machine learning used in or to support the Services.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.plenful.com
  train_ai:
    stance: conditional
    text: Plenful will not use PHI to train models for the benefit of other Plenful customers.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Plenful
provenance_date: '2026-11-10'
provider_name: Plenful
provider_slug: plenful
slug: plenful-ai-preferences
source_date: '2026-11-10'
source_filename: plenful-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.plenful.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Plenful\naid: plenful\nurl: https://www.plenful.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: Plenful will not use PHI to train models for the benefit of other Plenful customers.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: Plenful may receive, collect, access, use, store, transmit, analyze and/or process Service Data, Personal\n    Data and Usage Data as necessary to provide the Services, including through machine learning used in or to support\n    the Services.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n\
  \  stance: prohibited\n  text: (g) use any robot, spider, data scraping, or extraction tool or similar mechanism with respect to the Services\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.plenful.com\n"
source_yaml_url: https://artifacts.apis.io/plenful/ai-preferences/plenful-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Plenful's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Healthcare
- Pharmacy
- Artificial Intelligence
- Workflow Automation
- Machine Learning
- 340B
- Prior Authorization
---
