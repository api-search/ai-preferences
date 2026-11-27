---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: access, monitor, reproduce, distribute, transmit, broadcast, display, sell, license, copy or otherwise exploit any content, information and software of the Hostelworld Sites and/or Hostelworld Services, including but not limited to, user profiles and photos, using any robot, spider, scraper or other automated means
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
    llms_txt_url: https://www.hostelworld.com/llms.txt
    x-probed: https://hostelworld.com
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
name: Hostelworld
provenance_date: '2026-11-09'
provider_name: Hostelworld
provider_slug: hostelworld
slug: hostelworld-ai-preferences
source_date: '2026-11-09'
source_filename: hostelworld-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.hostelworld.com/legal/hostel-terms-and-conditions/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Hostelworld\naid: hostelworld\nurl: https://www.hostelworld.com/legal/hostel-terms-and-conditions/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: access, monitor, reproduce, distribute, transmit, broadcast, display, sell, license, copy or otherwise exploit\n    any content, information and software of the Hostelworld Sites and/or Hostelworld Services, including but not\n    limited\
  \ to, user profiles and photos, using any robot, spider, scraper or other automated means\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.hostelworld.com/llms.txt\n  x-probed: https://hostelworld.com\n"
source_yaml_url: https://artifacts.apis.io/hostelworld/ai-preferences/hostelworld-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Hostelworld's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Travel
- Accommodation
- Booking
- Hospitality
---
