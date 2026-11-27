---
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: otherwise using any automated means (including bots, scrapers, and spiders), to view, access or collect information
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: prohibited
    text: not to implement them into artificial intelligence or machine learning models
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.anghami.com
  train_ai:
    stance: prohibited
    text: you must not, and must not allow third parties to, use any content, data, materials or other information from the Site to directly or indirectly create, recreate, train, test, or otherwise improve new content and materials through any machine learning algorithms or artificial intelligence systems
  train_genai:
    stance: prohibited
    text: you must not, and must not allow third parties to, use any content, data, materials or other information from the Site to directly or indirectly create, recreate, train, test, or otherwise improve new content and materials through any machine learning algorithms or artificial intelligence systems
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Anghami
provenance_date: '2026-11-09'
provider_name: Anghami
provider_slug: anghami
slug: anghami-ai-preferences
source_date: '2026-11-09'
source_filename: anghami-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.anghami.com/legal
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Anghami\naid: anghami\nurl: https://www.anghami.com/legal\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: you must not, and must not allow third parties to, use any content, data, materials or other information\n    from the Site to directly or indirectly create, recreate, train, test, or otherwise improve new content and\n    materials through any machine learning algorithms or artificial intelligence systems\ntrain_genai:\n  stance: prohibited\n  text: you must not, and must not allow third parties to, use any content, data, materials or other information\n    from the Site to directly\
  \ or indirectly create, recreate, train, test, or otherwise improve new content and\n    materials through any machine learning algorithms or artificial intelligence systems\nai_use:\n  stance: prohibited\n  text: not to implement them into artificial intelligence or machine learning models\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: otherwise using any automated means (including bots, scrapers, and spiders), to view, access or collect\n    information\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.anghami.com\n"
source_yaml_url: https://artifacts.apis.io/anghami/ai-preferences/anghami-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
- agent_actions
summary_line: 4 quoted statements, read from Anghami's own page on 2026-11-09.
synthetic: false
tags:
- Music
- Streaming
- Middle East
- North-Africa
- Entertainment
---
