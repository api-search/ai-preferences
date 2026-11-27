---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You may not screen scrape or otherwise copy our Material without permission.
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
    aipref_header: null
    content_signals: null
    llms_txt_url: null
    x-probed: https://home.myfantasyleague.com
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
name: MyFantasyLeague API
provenance_date: '2026-11-10'
provider_name: MyFantasyLeague API
provider_slug: myfantasyleague
slug: myfantasyleague-ai-preferences
source_date: '2026-11-10'
source_filename: myfantasyleague-ai-preferences.yml
source_heading: AI Preferences
source_page: https://home.myfantasyleague.com/terms.html
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: MyFantasyLeague API\naid: myfantasyleague\nurl: https://home.myfantasyleague.com/terms.html\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: You may not screen scrape or otherwise copy our Material without permission.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: null\n  content_signals: null\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://home.myfantasyleague.com\n"
source_yaml_url: https://artifacts.apis.io/myfantasyleague/ai-preferences/myfantasyleague-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from MyFantasyLeague API's own page on 2026-11-10.
synthetic: false
tags:
- Fantasy Sports
- Football
- League-Management
- Custom Scoring
- Community
---
