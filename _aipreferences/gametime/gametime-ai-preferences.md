---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: conditional
    text: using any automated system, including without limitation “robots,” “spiders,” “offline readers,” etc., to access the Service in a manner that sends more request messages to the Gametime United servers than a human can reasonably produce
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
    x-probed: https://gametime.co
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
name: Gametime
provenance_date: '2026-11-09'
provider_name: Gametime
provider_slug: gametime
slug: gametime-ai-preferences
source_date: '2026-11-09'
source_filename: gametime-ai-preferences.yml
source_heading: AI Preferences
source_page: https://gametime.co/policies/terms-of-service/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Gametime\naid: gametime\nurl: https://gametime.co/policies/terms-of-service/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: using any automated system, including without limitation “robots,” “spiders,” “offline readers,” etc., to\n    access the Service in a manner that sends more request messages to the Gametime United servers than a human\n    can reasonably produce\nagent_purchases:\n\
  \  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://gametime.co\n"
source_yaml_url: https://artifacts.apis.io/gametime/ai-preferences/gametime-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Gametime's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Consumer
- Ticketing
- Event
- Ticketing Marketplace
- Sports
- Live Entertainment
- Mobile
---
