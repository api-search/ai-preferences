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
    llms_txt_url: https://www.a1.gallery/llms.txt
    x-probed: https://a1.gallery
  train_ai:
    stance: prohibited
    text: Training, testing or benchmarking an AI model on the data.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: A1 Gallery
provenance_date: '2026-11-09'
provider_name: A1 Gallery
provider_slug: a1-gallery
slug: a1-gallery-ai-preferences
source_date: '2026-11-09'
source_filename: a1-gallery-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.a1.gallery/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: A1 Gallery\naid: a1-gallery\nurl: https://www.a1.gallery/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Training, testing or benchmarking an AI model on the data.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.a1.gallery/llms.txt\n  x-probed: https://a1.gallery\n"
source_yaml_url: https://artifacts.apis.io/a1-gallery/ai-preferences/a1-gallery-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from A1 Gallery's own page on 2026-11-09.
synthetic: false
tags:
- Design
- Gallery
- Web
- Creative
---
