---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Realizar ingeniería inversa, scraping masivo, raspado automatizado o cualquier acceso programático no autorizado a las APIs o a los datos publicados.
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
    ai_txt_url: https://bettrails.com/ai.txt
    aipref_header: false
    content_signals: false
    llms_txt_url: https://bettrails.com/llms.txt
    x-probed: https://bettrails.com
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
name: Bettrails
provenance_date: '2026-11-09'
provider_name: Bettrails
provider_slug: bettrails-com
slug: bettrails-com-ai-preferences
source_date: '2026-11-09'
source_filename: bettrails-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://bettrails.com/terms.php
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Bettrails\naid: bettrails-com\nurl: https://bettrails.com/terms.php\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Realizar ingeniería inversa, scraping masivo, raspado automatizado o cualquier acceso programático no autorizado\n    a las APIs o a los datos publicados.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url:\
  \ https://bettrails.com/ai.txt\n  llms_txt_url: https://bettrails.com/llms.txt\n  x-probed: https://bettrails.com\n"
source_yaml_url: https://artifacts.apis.io/bettrails-com/ai-preferences/bettrails-com-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Bettrails's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Esports
- Analytics
- Real-Time Data
- Gaming
---
