---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Any “robot”, “bot”, “spider”, “scraper” or other automated device, program, tool, algorithm, code, process or methodology to access, obtain, copy, monitor or republish any portion of the site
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
    llms_txt_url: https://www.pragmaticsemi.com/llms.txt
    x-probed: https://www.pragmaticsemi.com
  train_ai:
    stance: prohibited
    text: Any automated analytical technique aimed at analysing text and data in digital form to generate information which includes but is not limited to patterns, trends and correlations.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Pragmatic
provenance_date: '2026-11-10'
provider_name: Pragmatic
provider_slug: pragmatic
slug: pragmatic-ai-preferences
source_date: '2026-11-10'
source_filename: pragmatic-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.pragmaticsemi.com/terms-and-conditions/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Pragmatic\naid: pragmatic\nurl: https://www.pragmaticsemi.com/terms-and-conditions/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Any automated analytical technique aimed at analysing text and data in digital form to generate information\n    which includes but is not limited to patterns, trends and correlations.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Any “robot”, “bot”, “spider”, “scraper” or other automated device, program, tool, algorithm,\
  \ code, process\n    or methodology to access, obtain, copy, monitor or republish any portion of the site\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.pragmaticsemi.com/llms.txt\n  x-probed: https://www.pragmaticsemi.com\n"
source_yaml_url: https://artifacts.apis.io/pragmatic/ai-preferences/pragmatic-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Pragmatic's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Semiconductors
- Hardware
- Manufacturing
- Flexible Electronics
- Integrated Circuits
- Foundry
- NFC
- RFID
- IoT
- United Kingdom
---
