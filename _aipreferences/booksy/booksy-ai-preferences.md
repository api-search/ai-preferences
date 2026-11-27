---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: to use automated tools (such as bots, crawlers, or scrapers) to collect data from the Booksy for Customers App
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
    llms_txt_url: https://booksy.com/llms.txt
    x-probed: https://booksy.com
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
name: Booksy
provenance_date: '2026-11-09'
provider_name: Booksy
provider_slug: booksy
slug: booksy-ai-preferences
source_date: '2026-11-09'
source_filename: booksy-ai-preferences.yml
source_heading: AI Preferences
source_page: https://booksy.com/en-us/p/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Booksy\naid: booksy\nurl: https://booksy.com/en-us/p/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: to use automated tools (such as bots, crawlers, or scrapers) to collect data from the Booksy for Customers\n    App\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://booksy.com/llms.txt\n\
  \  x-probed: https://booksy.com\n"
source_yaml_url: https://artifacts.apis.io/booksy/ai-preferences/booksy-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Booksy's own page on 2026-11-09.
synthetic: false
tags:
- Beauty
- Wellness
- Booking
- Appointments
- Scheduling
- Marketplace
- Salon
- Barbershops
- Spas
- Payments
- Small Business
- Webhook
---
