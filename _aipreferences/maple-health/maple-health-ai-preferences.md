---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: cause or launch any programs or scripts for the purpose of scraping, indexing, surveying, or otherwise data mining any portion of the Maple Platform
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
    content_signals: true
    llms_txt_url: https://www.getmaple.ca/llms.txt
    x-probed: https://www.getmaple.ca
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
name: Maple
provenance_date: '2026-11-10'
provider_name: Maple
provider_slug: maple-health
slug: maple-health-ai-preferences
source_date: '2026-11-10'
source_filename: maple-health-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.getmaple.ca/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Maple\naid: maple-health\nurl: https://www.getmaple.ca/terms/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: cause or launch any programs or scripts for the purpose of scraping, indexing, surveying, or otherwise data\n    mining any portion of the Maple Platform\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n \
  \ llms_txt_url: https://www.getmaple.ca/llms.txt\n  x-probed: https://www.getmaple.ca\n"
source_yaml_url: https://artifacts.apis.io/maple-health/ai-preferences/maple-health-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Maple's own page on 2026-11-10.
synthetic: false
tags:
- Healthcare
- Canada
- Telehealth
- Virtual Care
- Digital Health
- Mental Health
- e-Prescribing
- Remote Care
---
