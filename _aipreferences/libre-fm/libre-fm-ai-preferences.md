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
    content_signals: true
    llms_txt_url: null
    x-probed: https://libre.fm
  train_ai:
    stance: prohibited
    text: No part of this website may be used or reproduced in any manner for the purpose of training artificial intelligence technologies or systems.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Libre.fm
provenance_date: '2026-11-09'
provider_name: Libre.fm
provider_slug: libre-fm
slug: libre-fm-ai-preferences
source_date: '2026-11-09'
source_filename: libre-fm-ai-preferences.yml
source_heading: AI Preferences
source_page: https://libre.fm/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Libre.fm\naid: libre-fm\nurl: https://libre.fm/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: No part of this website may be used or reproduced in any manner for the purpose of training artificial intelligence\n    technologies or systems.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: null\n\
  \  x-probed: https://libre.fm\n"
source_yaml_url: https://artifacts.apis.io/libre-fm/ai-preferences/libre-fm-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from Libre.fm's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Music
- Open Source
- Scrobbling
- Community
---
