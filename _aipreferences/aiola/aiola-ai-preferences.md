---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: you may not use any robot, spider, crawler, scraper, site search or retrieval application, or any other automated device, process, or method to access, retrieve, index, scrape, or data-mine any content or information from the Site
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: The Platform’s Tools may include an option to use third party artificial intelligence tools and services
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://aiola.ai/llms.txt
    x-probed: https://aiola.ai
  train_ai:
    stance: allowed
    text: including by improving and training our artificial intelligence and machine learning models, for the purpose of enhance our Services and develop new features
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: aiOla
provenance_date: '2026-11-09'
provider_name: aiOla
provider_slug: aiola
slug: aiola-ai-preferences
source_date: '2026-11-09'
source_filename: aiola-ai-preferences.yml
source_heading: AI Preferences
source_page: https://aiola.ai/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: aiOla\naid: aiola\nurl: https://aiola.ai/terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: allowed\n  text: including by improving and training our artificial intelligence and machine learning models, for the purpose\n    of enhance our Services and develop new features\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: The Platform’s Tools may include an option to use third party artificial intelligence tools and services\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: you may not use any robot, spider, crawler, scraper,\
  \ site search or retrieval application, or any other\n    automated device, process, or method to access, retrieve, index, scrape, or data-mine any content or information\n    from the Site\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://aiola.ai/llms.txt\n  x-probed: https://aiola.ai\n"
source_yaml_url: https://artifacts.apis.io/aiola/ai-preferences/aiola-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from aiOla's own page on 2026-11-09.
synthetic: false
tags:
- Speech Recognition
- Speech-to-Text
- Text-to-Speech
- Voice AI
- Conversational AI
- Artificial Intelligence
- Machine Learning
- Audio
- Transcription
- Enterprise
---
