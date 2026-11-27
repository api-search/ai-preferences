---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: you may not engage or attempt to engage in the practices of “screen scraping,” “database scraping,” “data mining” or any other activity with the purpose of obtaining lists of users or other information from the doxo Services or that uses web “bots” or similar data gathering or extraction methods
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
    x-probed: https://www.doxo.com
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
name: doxo
provenance_date: '2026-11-09'
provider_name: doxo
provider_slug: doxo
slug: doxo-ai-preferences
source_date: '2026-11-09'
source_filename: doxo-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.doxo.com/w/legal/user/terms-of-service/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: doxo\naid: doxo\nurl: https://www.doxo.com/w/legal/user/terms-of-service/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: you may not engage or attempt to engage in the practices of “screen scraping,” “database scraping,” “data\n    mining” or any other activity with the purpose of obtaining lists of users or other information from the doxo\n    Services or that uses web “bots” or similar data gathering\
  \ or extraction methods\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.doxo.com\n"
source_yaml_url: https://artifacts.apis.io/doxo/ai-preferences/doxo-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from doxo's own page on 2026-11-09.
synthetic: false
tags:
- Bill Pay
- Fintech
- Consumer Services
- Payments
- Personal Finance
---
