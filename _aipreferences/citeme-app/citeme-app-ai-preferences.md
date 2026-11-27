---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Access or attempt to access the Service through automated means (bots, scrapers, crawlers) without prior written permission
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
    llms_txt_url: https://citeme.app/llms.txt
    x-probed: https://citeme.app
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
name: CiteMe
provenance_date: '2026-11-09'
provider_name: CiteMe
provider_slug: citeme-app
slug: citeme-app-ai-preferences
source_date: '2026-11-09'
source_filename: citeme-app-ai-preferences.yml
source_heading: AI Preferences
source_page: https://citeme.app/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: CiteMe\naid: citeme-app\nurl: https://citeme.app/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Access or attempt to access the Service through automated means (bots, scrapers, crawlers) without prior\n    written permission\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://citeme.app/llms.txt\n\
  \  x-probed: https://citeme.app\n"
source_yaml_url: https://artifacts.apis.io/citeme-app/ai-preferences/citeme-app-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from CiteMe's own page on 2026-11-09.
synthetic: false
tags:
- Citations
- Academic
- Tool
- Free
- Web App
---
