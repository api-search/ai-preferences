---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: (i) to spam, phish, pharm, pretext, spider, crawl, or scrape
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
    x-probed: https://mokker.ai
  train_ai:
    stance: prohibited
    text: (l) to use any part of our services for the purpose of training any machine learning model
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Mokker.ai
provenance_date: '2026-11-10'
provider_name: Mokker.ai
provider_slug: mokkerai
slug: mokkerai-ai-preferences
source_date: '2026-11-10'
source_filename: mokkerai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://mokker.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Mokker.ai\naid: mokkerai\nurl: https://mokker.ai/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: (l) to use any part of our services for the purpose of training any machine learning model\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: (i) to spam, phish, pharm, pretext, spider, crawl, or scrape\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url:\
  \ null\n  x-probed: https://mokker.ai\n"
source_yaml_url: https://artifacts.apis.io/mokkerai/ai-preferences/mokkerai-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Mokker.ai's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Image Processing
- Product Photography
- E-Commerce
- Background Removal
- Computer Vision
- Generative AI
---
