---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: access it through automated means such as scrapers or bots except as we expressly allow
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
    x-probed: https://astryke.com
  train_ai:
    stance: prohibited
    text: We do not use your projects, notes, or board content to train AI models, and we do not sell it.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Astryke
provenance_date: '2026-11-09'
provider_name: Astryke
provider_slug: astryke-com
slug: astryke-com-ai-preferences
source_date: '2026-11-09'
source_filename: astryke-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://astryke.com/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Astryke\naid: astryke-com\nurl: https://astryke.com/terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We do not use your projects, notes, or board content to train AI models, and we do not sell it.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: access it through automated means such as scrapers or bots except as we expressly allow\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n\
  \  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://astryke.com\n"
source_yaml_url: https://artifacts.apis.io/astryke-com/ai-preferences/astryke-com-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Astryke's own page on 2026-11-09.
synthetic: false
tags:
- Game Development
- Indie Tools
- Pixel Art
- Audio Generation
- Free Widgets
---
