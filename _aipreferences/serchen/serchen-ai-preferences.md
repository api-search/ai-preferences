---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: through automated, programmatic, or mechanical means (including bots, spiders, crawlers, scrapers, headless browsers, or data-mining tools)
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
    x-probed: https://www.serchen.com
  train_ai:
    stance: prohibited
    text: use any content or data from the Site to train, fine-tune, validate, evaluate, or improve any machine-learning model, generative AI system, or similar technology
  train_genai:
    stance: prohibited
    text: use any content or data from the Site to train, fine-tune, validate, evaluate, or improve any machine-learning model, generative AI system, or similar technology
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Serchen
provenance_date: '2026-11-10'
provider_name: Serchen
provider_slug: serchen
slug: serchen-ai-preferences
source_date: '2026-11-10'
source_filename: serchen-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.serchen.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Serchen\naid: serchen\nurl: https://www.serchen.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: use any content or data from the Site to train, fine-tune, validate, evaluate, or improve any machine-learning\n    model, generative AI system, or similar technology\ntrain_genai:\n  stance: prohibited\n  text: use any content or data from the Site to train, fine-tune, validate, evaluate, or improve any machine-learning\n    model, generative AI system, or similar technology\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n\
  \  stance: prohibited\n  text: through automated, programmatic, or mechanical means (including bots, spiders, crawlers, scrapers, headless\n    browsers, or data-mining tools)\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.serchen.com\n"
source_yaml_url: https://artifacts.apis.io/serchen/ai-preferences/serchen-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_actions
summary_line: 3 quoted statements, read from Serchen's own page on 2026-11-10.
synthetic: false
tags:
- Cloud Services
- Directory
- Software-as-a-Service
- Software Marketplace
- Reviews
- Business Software
- Vendor Discovery
- Comparison
- Lead Generation
---
