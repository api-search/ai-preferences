---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use any robot, spider, crawler, scraper, or other automatic device, process, software or queries that intercepts, “mines,” scrapes, extracts, or otherwise accesses the Services to monitor, extract, copy or collect information or data from or through the Services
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
    x-probed: https://www.duetti.co
  train_ai:
    stance: prohibited
    text: use the Services, or any data and content made available as part of the Services, for the development, training, fine-tuning or validation of artificial intelligence systems or models
  train_genai:
    stance: prohibited
    text: use the Services, or any data and content made available as part of the Services, for the development, training, fine-tuning or validation of artificial intelligence systems or models
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Duetti
provenance_date: '2026-11-09'
provider_name: Duetti
provider_slug: duetti
slug: duetti-ai-preferences
source_date: '2026-11-09'
source_filename: duetti-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.duetti.co/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Duetti\naid: duetti\nurl: https://www.duetti.co/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: use the Services, or any data and content made available as part of the Services, for the development, training,\n    fine-tuning or validation of artificial intelligence systems or models\ntrain_genai:\n  stance: prohibited\n  text: use the Services, or any data and content made available as part of the Services, for the development, training,\n    fine-tuning or validation of artificial intelligence systems or models\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance:\
  \ unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use any robot, spider, crawler, scraper, or other automatic device, process, software or queries that intercepts,\n    “mines,” scrapes, extracts, or otherwise accesses the Services to monitor, extract, copy or collect information\n    or data from or through the Services\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.duetti.co\n"
source_yaml_url: https://artifacts.apis.io/duetti/ai-preferences/duetti-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_actions
summary_line: 3 quoted statements, read from Duetti's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Music
- Music Rights
- Royalties
- Catalog Acquisition
- Music Finance
- Publishing
- Distribution
- Creator Economy
- Entertainment
---
