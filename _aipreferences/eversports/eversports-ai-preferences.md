---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Use the Services in any way that adversely affects the stability of the Eversports servers, e.g. by using, but not limited to, scrapers, crawlers or bots;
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
    x-probed: https://www.eversports.com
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
name: Eversports
provenance_date: '2026-11-09'
provider_name: Eversports
provider_slug: eversports
slug: eversports-ai-preferences
source_date: '2026-11-09'
source_filename: eversports-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.eversportsmanager.com/gtc
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Eversports\naid: eversports\nurl: https://www.eversportsmanager.com/gtc\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Use the Services in any way that adversely affects the stability of the Eversports servers, e.g. by using,\n    but not limited to, scrapers, crawlers or bots;\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url:\
  \ null\n  llms_txt_url: null\n  x-probed: https://www.eversports.com\n"
source_yaml_url: https://artifacts.apis.io/eversports/ai-preferences/eversports-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Eversports's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Sports
- Fitness
- Booking
- Scheduling
- Wellness
- GraphQL
- Reservations
- Event
---
