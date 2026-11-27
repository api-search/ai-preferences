---
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Use them instead of scraping our pages, stay within their rate limits, and send people to the event page to RSVP or buy tickets.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: You can use our listings to answer people's questions.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: https://events.aero/llms.txt
    x-probed: https://events.aero
  train_ai:
    stance: prohibited
    text: You must not copy the whole directory, publish it as your own or use it to train AI models.
  train_genai:
    stance: prohibited
    text: You must not copy the whole directory, publish it as your own or use it to train AI models.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Events.Aero
provenance_date: '2026-11-09'
provider_name: Events.Aero
provider_slug: events-aero
slug: events-aero-ai-preferences
source_date: '2026-11-09'
source_filename: events-aero-ai-preferences.yml
source_heading: AI Preferences
source_page: https://events.aero/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Events.Aero\naid: events-aero\nurl: https://events.aero/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: You must not copy the whole directory, publish it as your own or use it to train AI models.\ntrain_genai:\n  stance: prohibited\n  text: You must not copy the whole directory, publish it as your own or use it to train AI models.\nai_use:\n  stance: allowed\n  text: You can use our listings to answer people's questions.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Use them instead of scraping our pages, stay within their rate\
  \ limits, and send people to the event page\n    to RSVP or buy tickets.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://events.aero/llms.txt\n  x-probed: https://events.aero\n"
source_yaml_url: https://artifacts.apis.io/events-aero/ai-preferences/events-aero-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
- agent_actions
summary_line: 4 quoted statements, read from Events.Aero's own page on 2026-11-09.
synthetic: false
tags:
- Aviation
- Event
- Airshows
- Fly-ins
- Community
---
