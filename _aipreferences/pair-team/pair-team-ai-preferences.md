---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You may not use any scraper, crawler, spider, robot or other automated means of any kind to access or copy data on the Site
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: By using our automated telephone services or interactive text-messaging (SMS/MMS) features powered by artificial intelligence, which are part of the Services
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://pairteam.com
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
name: Pair Team
provenance_date: '2026-11-10'
provider_name: Pair Team
provider_slug: pair-team
slug: pair-team-ai-preferences
source_date: '2026-11-10'
source_filename: pair-team-ai-preferences.yml
source_heading: AI Preferences
source_page: https://pairteam.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Pair Team\naid: pair-team\nurl: https://pairteam.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: By using our automated telephone services or interactive text-messaging (SMS/MMS) features powered by artificial\n    intelligence, which are part of the Services\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: You may not use any scraper, crawler, spider, robot or other automated means of any kind to access or copy\n    data on the Site\nagent_purchases:\n\
  \  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://pairteam.com\n"
source_yaml_url: https://artifacts.apis.io/pair-team/ai-preferences/pair-team-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from Pair Team's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Health
- Healthcare
- Care Coordination
- Medicaid
- Medicare
- Care Management
- Social Determinants of Health
- Digital Health
---
