---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use any robot, spider, scraper, data mining tool, data gathering or extraction tool, or any other automated means, to access, collect, copy or record the Services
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
    x-probed: https://boombox.io
  train_ai:
    stance: allowed
    text: We may use artificial intelligence or machine learning algorithms to analyze you or your personal information (including the Content you submit to the Services).
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: boombox.io
provenance_date: '2026-11-09'
provider_name: boombox.io
provider_slug: boombox-io
slug: boombox-io-ai-preferences
source_date: '2026-11-09'
source_filename: boombox-io-ai-preferences.yml
source_heading: AI Preferences
source_page: https://boombox.io/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: boombox.io\naid: boombox-io\nurl: https://boombox.io/terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: allowed\n  text: We may use artificial intelligence or machine learning algorithms to analyze you or your personal information\n    (including the Content you submit to the Services).\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use any robot, spider, scraper, data mining tool, data gathering or extraction tool, or any other automated\n    means, to access,\
  \ collect, copy or record the Services\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://boombox.io\n"
source_yaml_url: https://artifacts.apis.io/boombox-io/ai-preferences/boombox-io-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from boombox.io's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Music
- Distribution
- AI Tools
- Platform
---
