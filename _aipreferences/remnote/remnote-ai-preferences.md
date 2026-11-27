---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use scripts, scrapers, or other tools to create a collection of RemNote content, retrieve profiles or user information, or otherwise perform any repetitive automated actions that RemNote has not been explicitly designed to allow.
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
    llms_txt_url: null
    x-probed: https://www.remnote.com
  train_ai:
    stance: conditional
    text: RemNote may collect, inspect, train machine learning models on, or otherwise use, or share with any relevant third party, your flashcard review history.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Remnote
provenance_date: '2026-11-10'
provider_name: Remnote
provider_slug: remnote
slug: remnote-ai-preferences
source_date: '2026-11-10'
source_filename: remnote-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.remnote.com/terms_of_service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Remnote\naid: remnote\nurl: https://www.remnote.com/terms_of_service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: RemNote may collect, inspect, train machine learning models on, or otherwise use, or share with any relevant\n    third party, your flashcard review history.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use scripts, scrapers, or other tools to create a collection of RemNote content, retrieve profiles or user\n    information,\
  \ or otherwise perform any repetitive automated actions that RemNote has not been explicitly designed\n    to allow.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.remnote.com\n"
source_yaml_url: https://artifacts.apis.io/remnote/ai-preferences/remnote-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Remnote's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Note Taking
- Knowledge Management
- Spaced Repetition
- Flashcards
- Education
- Productivity
- Plugin SDK
- Artificial Intelligence
- Learning
---
