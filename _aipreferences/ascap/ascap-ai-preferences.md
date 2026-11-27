---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: the use of webcrawler, spidering or other automated means to access, copy, index, process and/or store any content made available on or through the Services other than as expressly authorized by us is prohibited.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: in connection or combination with any data, information, content and/or materials generated or developed by, with or resulting from the use of any artificial intelligence and/or machine learning platforms, systems, applications, models or algorithms
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://ascap.com
  train_ai:
    stance: prohibited
    text: to develop, train, test, ground, fine tune or enhance any artificial intelligence and/or machine learning platforms, systems, applications, models or algorithms
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: ASCAP
provenance_date: '2026-11-09'
provider_name: ASCAP
provider_slug: ascap
slug: ascap-ai-preferences
source_date: '2026-11-09'
source_filename: ascap-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.ascap.com/help/legal/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: ASCAP\naid: ascap\nurl: https://www.ascap.com/help/legal/terms-of-use\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: to develop, train, test, ground, fine tune or enhance any artificial intelligence and/or machine learning\n    platforms, systems, applications, models or algorithms\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: in connection or combination with any data, information, content and/or materials generated or developed\n    by, with or resulting from the use of any artificial intelligence and/or machine learning platforms, systems,\n\
  \    applications, models or algorithms\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: the use of webcrawler, spidering or other automated means to access, copy, index, process and/or store any\n    content made available on or through the Services other than as expressly authorized by us is prohibited.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://ascap.com\n"
source_yaml_url: https://artifacts.apis.io/ascap/ai-preferences/ascap-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from ASCAP's own page on 2026-11-09.
synthetic: false
tags:
- Music
- Licensing
- Royalties
- Non-Profit
- Creators
---
