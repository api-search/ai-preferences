---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: any automated use of the system (e.g., scraping the Services or using automated scripts, spiders, robots, crawlers, harvesting or data mining tools)
  agent_onboarding:
    stance: prohibited
    text: by the use of bots, botnets, scripts, apps, plugins, extensions or other automated means to register Accounts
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
    x-probed: https://www.builderprime.com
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
name: Builder Prime
provenance_date: '2026-11-09'
provider_name: Builder Prime
provider_slug: builder-prime
slug: builder-prime-ai-preferences
source_date: '2026-11-09'
source_filename: builder-prime-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.builderprime.com/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Builder Prime\naid: builder-prime\nurl: https://www.builderprime.com/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: by the use of bots, botnets, scripts, apps, plugins, extensions or other automated means to register Accounts\nagent_actions:\n  stance: prohibited\n  text: any automated use of the system (e.g., scraping the Services or using automated scripts, spiders, robots,\n    crawlers, harvesting or data mining tools)\nagent_purchases:\n\
  \  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.builderprime.com\n"
source_yaml_url: https://artifacts.apis.io/builder-prime/ai-preferences/builder-prime-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
summary_line: 2 quoted statements, read from Builder Prime's own page on 2026-11-09.
synthetic: false
tags:
- Company
- CRM
- Home Improvement
- Construction
- Contractors
- Remodeling
- Sales
- Estimating
- Project Management
- Lead Management
- Field Service Management
- Software-as-a-Service
---
