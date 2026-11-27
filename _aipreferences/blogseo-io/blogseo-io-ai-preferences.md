---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: access the Service through automated means (including bots, scrapers, or scripts) except through documented APIs we expressly make available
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
    llms_txt_url: https://www.blogseo.io/llms.txt
    x-probed: https://blogseo.io
  train_ai:
    stance: conditional
    text: use the Service to train, fine-tune, or evaluate any model, product, or service that competes with BlogSEO
  train_genai:
    stance: conditional
    text: use the Service to train, fine-tune, or evaluate any model, product, or service that competes with BlogSEO
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: BlogSEO
provenance_date: '2026-11-09'
provider_name: BlogSEO
provider_slug: blogseo-io
slug: blogseo-io-ai-preferences
source_date: '2026-11-09'
source_filename: blogseo-io-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.blogseo.io/tos
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: BlogSEO\naid: blogseo-io\nurl: https://www.blogseo.io/tos\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: use the Service to train, fine-tune, or evaluate any model, product, or service that competes with BlogSEO\ntrain_genai:\n  stance: conditional\n  text: use the Service to train, fine-tune, or evaluate any model, product, or service that competes with BlogSEO\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: access the Service through automated means (including bots, scrapers, or scripts)\
  \ except through documented\n    APIs we expressly make available\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://www.blogseo.io/llms.txt\n  x-probed: https://blogseo.io\n"
source_yaml_url: https://artifacts.apis.io/blogseo-io/ai-preferences/blogseo-io-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_actions
summary_line: 3 quoted statements, read from BlogSEO's own page on 2026-11-09.
synthetic: false
tags:
- SEO
- Artificial Intelligence
- Content Generation
- Marketing
- Automation
---
