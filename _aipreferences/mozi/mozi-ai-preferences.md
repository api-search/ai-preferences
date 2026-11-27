---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use any manual or automated software, devices or other processes (including but not limited to spiders, robots, scrapers, crawlers, avatars, data mining tools, or the like) to “scrape” or download data from any web pages contained in the Application
  agent_onboarding:
    stance: prohibited
    text: You agree not to create an Account using a false identity or information, or on behalf of someone other than yourself.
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
    x-probed: https://mozi.app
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
name: Mozi
provenance_date: '2026-11-10'
provider_name: Mozi
provider_slug: mozi
slug: mozi-ai-preferences
source_date: '2026-11-10'
source_filename: mozi-ai-preferences.yml
source_heading: AI Preferences
source_page: https://mozi.app/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Mozi\naid: mozi\nurl: https://mozi.app/terms-of-use\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: You agree not to create an Account using a false identity or information, or on behalf of someone other\n    than yourself.\nagent_actions:\n  stance: prohibited\n  text: use any manual or automated software, devices or other processes (including but not limited to spiders,\n    robots, scrapers, crawlers, avatars, data mining\
  \ tools, or the like) to “scrape” or download data from any web\n    pages contained in the Application\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://mozi.app\n"
source_yaml_url: https://artifacts.apis.io/mozi/ai-preferences/mozi-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
summary_line: 2 quoted statements, read from Mozi's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Social Network
- Consumer App
- Mobile
- Privacy
- Contacts
- Event
- Location
---
