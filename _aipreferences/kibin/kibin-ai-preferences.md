---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: (h) use automated tools to scrape or extract data from the Services
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: For the Study App, this includes processing your content through AI services to generate quizzes, flashcards, summaries, and explanations.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: null
    x-probed: https://kibin.com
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
name: Kibin
provenance_date: '2026-11-09'
provider_name: Kibin
provider_slug: kibin
slug: kibin-ai-preferences
source_date: '2026-11-09'
source_filename: kibin-ai-preferences.yml
source_heading: AI Preferences
source_page: https://kibin.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Kibin\naid: kibin\nurl: https://kibin.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: For the Study App, this includes processing your content through AI services to generate quizzes, flashcards,\n    summaries, and explanations.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: (h) use automated tools to scrape or extract data from the Services\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals:\
  \ true\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://kibin.com\n"
source_yaml_url: https://artifacts.apis.io/kibin/ai-preferences/kibin-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from Kibin's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Education
- EdTech
- Study Tools
- AI Study Assistant
- Academic Writing
- Essay Editing
- Flashcards
- Students
- Consumer App
---
