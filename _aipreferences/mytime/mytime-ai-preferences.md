---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Accessing, monitoring or copying any content or information from this Site using any robot, spider, scraper or other automated means or any manual process for any purpose without our express written permission;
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
    llms_txt_url: https://get.mytime.com/llms.txt
    x-probed: https://get.mytime.com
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
name: MyTime
provenance_date: '2026-11-10'
provider_name: MyTime
provider_slug: mytime
slug: mytime-ai-preferences
source_date: '2026-11-10'
source_filename: mytime-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.mytime.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: MyTime\naid: mytime\nurl: https://www.mytime.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Accessing, monitoring or copying any content or information from this Site using any robot, spider, scraper\n    or other automated means or any manual process for any purpose without our express written permission;\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header:\
  \ false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://get.mytime.com/llms.txt\n  x-probed: https://get.mytime.com\n"
source_yaml_url: https://artifacts.apis.io/mytime/ai-preferences/mytime-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from MyTime's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Scheduling
- Appointments
- Booking
- Point-of-Sale
- Payments
- Retail
- Franchise
- Business Management
- Salon Software
---
