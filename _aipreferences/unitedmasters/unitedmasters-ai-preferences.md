---
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: scrape, access, monitor, index, frame, link, or copy any Content, User Content, or information on the Services by accessing the Services in an automated way, using any robot, spider, scraper, web crawler
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: deploy, commercialize, license, sublicense, and distribute any models trained pursuant to (i) above
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://unitedmasters.com
  train_ai:
    stance: conditional
    text: to train, develop, test, validate, and improve machine learning and artificial intelligence models
  train_genai:
    stance: conditional
    text: for the purpose of generating AI-produced outputs
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: UnitedMasters
provenance_date: '2026-11-10'
provider_name: UnitedMasters
provider_slug: unitedmasters
slug: unitedmasters-ai-preferences
source_date: '2026-11-10'
source_filename: unitedmasters-ai-preferences.yml
source_heading: AI Preferences
source_page: https://unitedmasters.com/en/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: UnitedMasters\naid: unitedmasters\nurl: https://unitedmasters.com/en/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: to train, develop, test, validate, and improve machine learning and artificial intelligence models\ntrain_genai:\n  stance: conditional\n  text: for the purpose of generating AI-produced outputs\nai_use:\n  stance: conditional\n  text: deploy, commercialize, license, sublicense, and distribute any models trained pursuant to (i) above\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: scrape, access, monitor, index,\
  \ frame, link, or copy any Content, User Content, or information on the Services\n    by accessing the Services in an automated way, using any robot, spider, scraper, web crawler\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://unitedmasters.com\n"
source_yaml_url: https://artifacts.apis.io/unitedmasters/ai-preferences/unitedmasters-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
- agent_actions
summary_line: 4 quoted statements, read from UnitedMasters's own page on 2026-11-10.
synthetic: false
tags:
- Music
- Music Distribution
- Streaming
- Royalties
- Creator Economy
- Entertainment
- Media
---
