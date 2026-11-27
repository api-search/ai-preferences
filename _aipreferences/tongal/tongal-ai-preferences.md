---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Users are prohibited from using automated systems, including without limitation bots, crawlers, spiders, scrapers, or other automated tools to access, collect, or extract content from this Website (such as, but not limited to video content) without our explicit written permission.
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
    x-probed: https://tongal.com
  train_ai:
    stance: prohibited
    text: Content on this Website may not be used for training artificial intelligence models, machine learning systems, or similar automated learning processes without our explicit written permission.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Tongal
provenance_date: '2026-11-10'
provider_name: Tongal
provider_slug: tongal
slug: tongal-ai-preferences
source_date: '2026-11-10'
source_filename: tongal-ai-preferences.yml
source_heading: AI Preferences
source_page: https://tongal.com/about/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Tongal\naid: tongal\nurl: https://tongal.com/about/terms-of-use\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Content on this Website may not be used for training artificial intelligence models, machine learning systems,\n    or similar automated learning processes without our explicit written permission.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Users are prohibited from using automated systems, including without limitation bots, crawlers,\
  \ spiders,\n    scrapers, or other automated tools to access, collect, or extract content from this Website (such as, but not\n    limited to video content) without our explicit written permission.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://tongal.com\n"
source_yaml_url: https://artifacts.apis.io/tongal/ai-preferences/tongal-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Tongal's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Consumer
- Video
- Creative
- Crowdsourcing
- Content Production
- Marketing
---
