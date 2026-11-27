---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: (h) “crawl,” “scrape,” or “spider” any page, data, or portion of or relating to the Services (through use of manual or automated means)
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: We use the services of third-party providers to provide certain features or functionalities that utilize artificial intelligence or machine learning models
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://superops.com/llms.txt
    x-probed: https://superops.com
  train_ai:
    stance: prohibited
    text: (i) to train or develop artificial intelligence, machine learning models or related AI technology, either for Yourself or for any third-party, except as expressly permitted by Us
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: SuperOps
provenance_date: '2026-11-10'
provider_name: SuperOps
provider_slug: superops
slug: superops-ai-preferences
source_date: '2026-11-10'
source_filename: superops-ai-preferences.yml
source_heading: AI Preferences
source_page: https://superops.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: SuperOps\naid: superops\nurl: https://superops.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: (i) to train or develop artificial intelligence, machine learning models or related AI technology, either\n    for Yourself or for any third-party, except as expressly permitted by Us\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: We use the services of third-party providers to provide certain features or functionalities that utilize\n    artificial intelligence or machine learning models\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n\
  \  stance: prohibited\n  text: (h) “crawl,” “scrape,” or “spider” any page, data, or portion of or relating to the Services (through use\n    of manual or automated means)\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://superops.com/llms.txt\n  x-probed: https://superops.com\n"
source_yaml_url: https://artifacts.apis.io/superops/ai-preferences/superops-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from SuperOps's own page on 2026-11-10.
synthetic: false
tags:
- Company
- It Management Software
- PSA
- RMM
- MSP
- Service Desk
- Endpoint Management
- IT Documentation
- GraphQL
---
