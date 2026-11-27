---
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: scraping, crawling, or otherwise extracting data or content from Marker using automated tools or scripts
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: When you work on a document, Marker's AI analyses that document to understand its characteristics, such as the intended audience, genre, form, and tone.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://marker.page
  train_ai:
    stance: prohibited
    text: we don't use your writing to train third-party AI models
  train_genai:
    stance: prohibited
    text: Your writing is never used for their model training.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Marker
provenance_date: '2026-11-10'
provider_name: Marker
provider_slug: marker
slug: marker-ai-preferences
source_date: '2026-11-10'
source_filename: marker-ai-preferences.yml
source_heading: AI Preferences
source_page: https://marker.page/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Marker\naid: marker\nurl: https://marker.page/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: we don't use your writing to train third-party AI models\ntrain_genai:\n  stance: prohibited\n  text: Your writing is never used for their model training.\nai_use:\n  stance: conditional\n  text: When you work on a document, Marker's AI analyses that document to understand its characteristics, such\n    as the intended audience, genre, form, and tone.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: scraping, crawling, or otherwise extracting\
  \ data or content from Marker using automated tools or scripts\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://marker.page\n"
source_yaml_url: https://artifacts.apis.io/marker/ai-preferences/marker-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
- agent_actions
summary_line: 4 quoted statements, read from Marker's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Future Of Work
- Writing
- Productivity
- Text Editor
- Web App
---
