---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You agree not to use or launch any automated system, including without limitation, "robots," "spiders," or "offline readers," that accesses the Service in a manner that attempts to forge the presence of a user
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
    x-probed: https://webcomicsapp.com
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
name: WebComics
provenance_date: '2026-11-10'
provider_name: WebComics
provider_slug: webcomicsapp
slug: webcomicsapp-ai-preferences
source_date: '2026-11-10'
source_filename: webcomicsapp-ai-preferences.yml
source_heading: AI Preferences
source_page: https://webcomicsapp.com/en/server/service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: WebComics\naid: webcomicsapp\nurl: https://webcomicsapp.com/en/server/service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: You agree not to use or launch any automated system, including without limitation, \"robots,\" \"spiders,\"\n    or \"offline readers,\" that accesses the Service in a manner that attempts to forge the presence of a user\nagent_purchases:\n  stance: unstated\n  text: null\n\
  signals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://webcomicsapp.com\n"
source_yaml_url: https://artifacts.apis.io/webcomicsapp/ai-preferences/webcomicsapp-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from WebComics's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Comics
- Manga
- Manhwa
- Manhua
- Entertainment
- Reading
- Mobile App
---
