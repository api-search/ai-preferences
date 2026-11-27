---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: you agree that you will not use, or permit anyone else to use, any robot, scraper, spider or other automated devices or means to access or use the site for any purpose without the prior express written consent of Sonnet.
  agent_onboarding:
    stance: prohibited
    text: introduce software or automated agents to the site, or access the site so as to generate automated messages (except as may be expressly contemplated by any functionality that Sonnet chooses to make available on the site)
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
    llms_txt_url: https://www.sonnet.ca/llms.txt
    x-probed: https://www.sonnet.ca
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
name: Sonnet Insurance
provenance_date: '2026-11-10'
provider_name: Sonnet Insurance
provider_slug: sonnet-insurance
slug: sonnet-insurance-ai-preferences
source_date: '2026-11-10'
source_filename: sonnet-insurance-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.sonnet.ca/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Sonnet Insurance\naid: sonnet-insurance\nurl: https://www.sonnet.ca/terms-of-use\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: introduce software or automated agents to the site, or access the site so as to generate automated messages\n    (except as may be expressly contemplated by any functionality that Sonnet chooses to make available on the site)\nagent_actions:\n  stance: prohibited\n  text: you agree that you will not use, or permit anyone\
  \ else to use, any robot, scraper, spider or other automated\n    devices or means to access or use the site for any purpose without the prior express written consent of Sonnet.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.sonnet.ca/llms.txt\n  x-probed: https://www.sonnet.ca\n"
source_yaml_url: https://artifacts.apis.io/sonnet-insurance/ai-preferences/sonnet-insurance-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
summary_line: 2 quoted statements, read from Sonnet Insurance's own page on 2026-11-10.
synthetic: false
tags:
- Insurance
- Canada
- Property and Casualty
- Auto Insurance
- Home Insurance
- Insurtech
- Direct to Consumer
- Underwriting
- Claims
---
