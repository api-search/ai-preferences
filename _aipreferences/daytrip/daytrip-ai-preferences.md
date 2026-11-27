---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: to use any “deep-link”, “page-scrape”, “robot”, “spider”, or other automatic device, program, algorithm, or methodology, or any similar or equivalent manual process, frame or mirror, or scrape the Content of this Platform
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
    content_signals: true
    llms_txt_url: https://daytrip.com/llms.txt
    x-probed: https://daytrip.com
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
name: Daytrip
provenance_date: '2026-11-09'
provider_name: Daytrip
provider_slug: daytrip
slug: daytrip-ai-preferences
source_date: '2026-11-09'
source_filename: daytrip-ai-preferences.yml
source_heading: AI Preferences
source_page: https://daytrip.com/en/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Daytrip\naid: daytrip\nurl: https://daytrip.com/en/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: to use any “deep-link”, “page-scrape”, “robot”, “spider”, or other automatic device, program, algorithm,\n    or methodology, or any similar or equivalent manual process, frame or mirror, or scrape the Content of this\n    Platform\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n\
  \  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://daytrip.com/llms.txt\n  x-probed: https://daytrip.com\n"
source_yaml_url: https://artifacts.apis.io/daytrip/ai-preferences/daytrip-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Daytrip's own page on 2026-11-09.
synthetic: false
tags:
- Travel
- Transportation
- Booking
- Platform
---
