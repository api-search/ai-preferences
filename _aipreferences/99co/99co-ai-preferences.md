---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: All automated, programmatic, scripted, robotic, bulk or otherwise non-human queries, requests, retrievals, downloads or accesses to the Sites or the Services are prohibited except as expressly permitted under this clause or with the prior written consent of 99 Group.
  agent_onboarding:
    stance: conditional
    text: You agree that you will not permit or cause your Account to be controlled by a bot (as defined in the POFMA) without the prior written authorisation of 99 Group.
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
    x-probed: https://99.co
  train_ai:
    stance: prohibited
    text: Any use of the Sites, the Services or any content, data or output obtained from or through them to train, develop, fine-tune, validate, benchmark or improve any machine-learning model, artificial-intelligence system, automated valuation model, database, dataset or other product or service
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: 99.co
provenance_date: '2026-11-09'
provider_name: 99.co
provider_slug: 99co
slug: 99co-ai-preferences
source_date: '2026-11-09'
source_filename: 99co-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.99.co/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: 99.co\naid: 99co\nurl: https://www.99.co/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Any use of the Sites, the Services or any content, data or output obtained from or through them to train,\n    develop, fine-tune, validate, benchmark or improve any machine-learning model, artificial-intelligence system,\n    automated valuation model, database, dataset or other product or service\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: conditional\n  text: You agree that you will not permit or cause your Account\
  \ to be controlled by a bot (as defined in the POFMA)\n    without the prior written authorisation of 99 Group.\nagent_actions:\n  stance: prohibited\n  text: All automated, programmatic, scripted, robotic, bulk or otherwise non-human queries, requests, retrievals,\n    downloads or accesses to the Sites or the Services are prohibited except as expressly permitted under this clause\n    or with the prior written consent of 99 Group.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://99.co\n"
source_yaml_url: https://artifacts.apis.io/99co/ai-preferences/99co-ai-preferences.yml
stated_fields:
- train_ai
- agent_onboarding
- agent_actions
summary_line: 3 quoted statements, read from 99.co's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Real Estate
- PropTech
- Property Listings
- Real Estate Marketplace
- Property Search
- Singapore
- Indonesia
- Housing
---
