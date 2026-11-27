---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use any manual or automated software, devices or other processes (including but not limited to spiders, robots, scrapers, crawlers, avatars, data mining tools or the like) to “scrape,” “crawl” or “spider” any pages contained in Company Properties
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
    x-probed: https://www.functionalfi.com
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
name: Functional Finance
provenance_date: '2026-11-09'
provider_name: Functional Finance
provider_slug: functional-finance
slug: functional-finance-ai-preferences
source_date: '2026-11-09'
source_filename: functional-finance-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.functionalfi.com/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Functional Finance\naid: functional-finance\nurl: https://www.functionalfi.com/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use any manual or automated software, devices or other processes (including but not limited to spiders,\n    robots, scrapers, crawlers, avatars, data mining tools or the like) to “scrape,” “crawl” or “spider” any pages\n    contained\
  \ in Company Properties\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.functionalfi.com\n"
source_yaml_url: https://artifacts.apis.io/functional-finance/ai-preferences/functional-finance-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Functional Finance's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Insurance
- Fintech
- Payments
- Billing
---
