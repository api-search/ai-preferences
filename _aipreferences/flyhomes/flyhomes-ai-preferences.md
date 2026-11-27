---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use any robot, spider, scraper, or other automated means to access or use the Services.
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
    llms_txt_url: https://flyhomes.com/llms.txt
    x-probed: https://flyhomes.com
  train_ai:
    stance: allowed
    text: information provided to our GAIS may be used to continuously train the GAIS
  train_genai:
    stance: allowed
    text: information provided to our GAIS may be used to continuously train the GAIS
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: FlyHomes
provenance_date: '2026-11-09'
provider_name: FlyHomes
provider_slug: flyhomes
slug: flyhomes-ai-preferences
source_date: '2026-11-09'
source_filename: flyhomes-ai-preferences.yml
source_heading: AI Preferences
source_page: https://flyhomes.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: FlyHomes\naid: flyhomes\nurl: https://flyhomes.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: allowed\n  text: information provided to our GAIS may be used to continuously train the GAIS\ntrain_genai:\n  stance: allowed\n  text: information provided to our GAIS may be used to continuously train the GAIS\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use any robot, spider, scraper, or other automated means to access or use the Services.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n \
  \ aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://flyhomes.com/llms.txt\n  x-probed: https://flyhomes.com\n"
source_yaml_url: https://artifacts.apis.io/flyhomes/ai-preferences/flyhomes-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_actions
summary_line: 3 quoted statements, read from FlyHomes's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Real Estate
- PropTech
- Mortgage
- Lending
- Fintech
- Financial Services
- Home Buying
---
