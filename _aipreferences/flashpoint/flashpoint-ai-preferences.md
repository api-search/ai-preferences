---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Will not use automated means, including spiders, robots, scrapers, crawlers, data mining tools, or the like to download or extract data from the Website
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
    x-probed: https://flashpoint.io
  train_ai:
    stance: allowed
    text: 'Information and data individuals submit to Flashpoint (including data exchanged through AI tools) may be used by Flashpoint for business purposes, including, without limitation: Sales, marketing, quality assurance. Product improvement and training of our underlying AI models.'
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Flashpoint
provenance_date: '2026-11-09'
provider_name: Flashpoint
provider_slug: flashpoint
slug: flashpoint-ai-preferences
source_date: '2026-11-09'
source_filename: flashpoint-ai-preferences.yml
source_heading: AI Preferences
source_page: https://flashpoint.io/terms-of-service/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Flashpoint\naid: flashpoint\nurl: https://flashpoint.io/terms-of-service/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: allowed\n  text: 'Information and data individuals submit to Flashpoint (including data exchanged through AI tools) may be\n    used by Flashpoint for business purposes, including, without limitation: Sales, marketing, quality assurance.\n    Product improvement and training of our underlying AI models.'\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n\
  \  text: Will not use automated means, including spiders, robots, scrapers, crawlers, data mining tools, or the like\n    to download or extract data from the Website\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://flashpoint.io\n"
source_yaml_url: https://artifacts.apis.io/flashpoint/ai-preferences/flashpoint-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Flashpoint's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Threat Intelligence
- Cybersecurity
- Security
- Fraud Prevention
- Vulnerability Management
- Dark Web
- Data
- Data Analytics
---
