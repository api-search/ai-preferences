---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You must not use any automated tools (including bots, spiders, scrapers, or crawlers) to access, monitor, copy, or extract content from our Site or Platform, except to the extent that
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
    x-probed: https://trismik.com
  train_ai:
    stance: allowed
    text: By using Ziggy, you consent to Trismik using your Ziggy interaction data to train and improve the Ziggy AI model, as further described in our Privacy Policy.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Trismik
provenance_date: '2026-11-10'
provider_name: Trismik
provider_slug: trismik
slug: trismik-ai-preferences
source_date: '2026-11-10'
source_filename: trismik-ai-preferences.yml
source_heading: AI Preferences
source_page: https://trismik.com/terms.html
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Trismik\naid: trismik\nurl: https://trismik.com/terms.html\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: allowed\n  text: By using Ziggy, you consent to Trismik using your Ziggy interaction data to train and improve the Ziggy\n    AI model, as further described in our Privacy Policy.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: You must not use any automated tools (including bots, spiders, scrapers, or crawlers) to access, monitor,\n    copy, or extract content\
  \ from our Site or Platform, except to the extent that\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://trismik.com\n"
source_yaml_url: https://artifacts.apis.io/trismik/ai-preferences/trismik-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Trismik's own page on 2026-11-10.
synthetic: false
tags:
- Company
---
