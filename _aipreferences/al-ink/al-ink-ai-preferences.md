---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: scrape card pages and other users' data with crawlers or automation
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: The assistant replies using only what that card page has already made public
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://al.ink/llms.txt
    x-probed: https://al.ink
  train_ai:
    stance: prohibited
    text: limited license to host, store, process, transmit and display that content solely to operate and provide the service
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: alink
provenance_date: '2026-11-09'
provider_name: alink
provider_slug: al-ink
slug: al-ink-ai-preferences
source_date: '2026-11-09'
source_filename: al-ink-ai-preferences.yml
source_heading: AI Preferences
source_page: https://al.ink/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: alink\naid: al-ink\nurl: https://al.ink/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: limited license to host, store, process, transmit and display that content solely to operate and provide\n    the service\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: The assistant replies using only what that card page has already made public\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: scrape card pages and other users' data with crawlers or automation\nagent_purchases:\n  stance: unstated\n  text:\
  \ null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://al.ink/llms.txt\n  x-probed: https://al.ink\n"
source_yaml_url: https://artifacts.apis.io/al-ink/ai-preferences/al-ink-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from alink's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Automation
- Public-Page
- No Sign Up
- Link-Service
---
