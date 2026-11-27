---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use of automated scripts, bots, or AI agents to create, purchase, or resell tickets is prohibited unless expressly authorized by Eventnoire.
  agent_onboarding:
    stance: prohibited
    text: Use of automated scripts, bots, or AI agents to create, purchase, or resell tickets is prohibited unless expressly authorized by Eventnoire.
  agent_purchases:
    stance: prohibited
    text: Use of automated scripts, bots, or AI agents to create, purchase, or resell tickets is prohibited unless expressly authorized by Eventnoire.
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://eventnoire.com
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
name: Eventnoire
provenance_date: '2026-11-09'
provider_name: Eventnoire
provider_slug: eventnoire
slug: eventnoire-ai-preferences
source_date: '2026-11-09'
source_filename: eventnoire-ai-preferences.yml
source_heading: AI Preferences
source_page: https://info.eventnoire.com/terms-and-conditions/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Eventnoire\naid: eventnoire\nurl: https://info.eventnoire.com/terms-and-conditions/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: Use of automated scripts, bots, or AI agents to create, purchase, or resell tickets is prohibited unless\n    expressly authorized by Eventnoire.\nagent_actions:\n  stance: prohibited\n  text: Use of automated scripts, bots, or AI agents to create, purchase, or resell tickets is prohibited unless\n    expressly authorized\
  \ by Eventnoire.\nagent_purchases:\n  stance: prohibited\n  text: Use of automated scripts, bots, or AI agents to create, purchase, or resell tickets is prohibited unless\n    expressly authorized by Eventnoire.\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://eventnoire.com\n"
source_yaml_url: https://artifacts.apis.io/eventnoire/ai-preferences/eventnoire-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
- agent_purchases
summary_line: 3 quoted statements, read from Eventnoire's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Event
- Ticketing
- Event Discovery
- Event Management
- Culture
- Consumer
---
