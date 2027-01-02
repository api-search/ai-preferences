---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use automated systems (bots, scrapers) without permission
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: prohibited
    text: We never send them to an AI system, never let an AI system quote them, and never use them to train, refine, or improve any AI system.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: https://doxa.app/llms.txt
    x-probed: https://doxa.app
  train_ai:
    stance: prohibited
    text: We never send them to an AI system, never let an AI system quote them, and never use them to train, refine, or improve any AI system.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: doxa-app
provenance_date: '2026-11-09'
provider_name: doxa-app
provider_slug: doxa-app
slug: doxa-app-ai-preferences
source_date: '2026-11-09'
source_filename: doxa-app-ai-preferences.yml
source_heading: AI Preferences
source_page: https://doxa.app/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: doxa-app\naid: doxa-app\nurl: https://doxa.app/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We never send them to an AI system, never let an AI system quote them, and never use them to train, refine,\n    or improve any AI system.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: prohibited\n  text: We never send them to an AI system, never let an AI system quote them, and never use them to train, refine,\n    or improve any AI system.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use automated systems (bots,\
  \ scrapers) without permission\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://doxa.app/llms.txt\n  x-probed: https://doxa.app\n"
source_yaml_url: https://artifacts.apis.io/doxa-app/ai-preferences/doxa-app-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from doxa-app's own page on 2026-11-09.
synthetic: false
tags:
- Faith
- Community
- Mobile App
- Bible Resources
- Prophetic
---
