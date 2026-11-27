---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: unstated
    text: null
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
    llms_txt_url: https://belcome.app/llms.txt
    x-probed: https://belcome.app
  train_ai:
    stance: prohibited
    text: We use Client Data only to provide the Service to you, to keep it secure and working, and as the law requires.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Belcome
provenance_date: '2026-11-09'
provider_name: Belcome
provider_slug: belcome-app
slug: belcome-app-ai-preferences
source_date: '2026-11-09'
source_filename: belcome-app-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.belcome.app/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Belcome\naid: belcome-app\nurl: https://www.belcome.app/terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We use Client Data only to provide the Service to you, to keep it secure and working, and as the law requires.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://belcome.app/llms.txt\n\
  \  x-probed: https://belcome.app\n"
source_yaml_url: https://artifacts.apis.io/belcome-app/ai-preferences/belcome-app-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from Belcome's own page on 2026-11-09.
synthetic: false
tags:
- Booking
- Salon
- Spa
- Software-as-a-Service
- Healthcare
---
