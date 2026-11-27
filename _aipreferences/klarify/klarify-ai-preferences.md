---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use any automated system (bot, spider, etc.) to access the Services;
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
    llms_txt_url: https://www.klarify.ca/llms.txt
    x-probed: https://www.klarify.ca
  train_ai:
    stance: prohibited
    text: Klarify does not use your session data to train AI models, and our AI and transcription providers do not train on it.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Klarify
provenance_date: '2026-11-09'
provider_name: Klarify
provider_slug: klarify
slug: klarify-ai-preferences
source_date: '2026-11-09'
source_filename: klarify-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.klarify.ca/legal/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Klarify\naid: klarify\nurl: https://www.klarify.ca/legal/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Klarify does not use your session data to train AI models, and our AI and transcription providers do not\n    train on it.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use any automated system (bot, spider, etc.) to access the Services;\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n\
  \  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.klarify.ca/llms.txt\n  x-probed: https://www.klarify.ca\n"
source_yaml_url: https://artifacts.apis.io/klarify/ai-preferences/klarify-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Klarify's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Healthcare
- Mental Health
- Artificial Intelligence
- Clinical Documentation
- Medical Records
- Insurance
- Practice Management
- Vertical SaaS
- Directory
---
