---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use bots, scrapers, or automated tools without express permission (except as allowed via documented APIs).
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: prohibited
    text: Use a buying/purchasing agent to transact on the Services unless expressly permitted.
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.elyrasystems.com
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
name: Elyra
provenance_date: '2026-11-09'
provider_name: Elyra
provider_slug: elyra
slug: elyra-ai-preferences
source_date: '2026-11-09'
source_filename: elyra-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.elyrasystems.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Elyra\naid: elyra\nurl: https://www.elyrasystems.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use bots, scrapers, or automated tools without express permission (except as allowed via documented APIs).\nagent_purchases:\n  stance: prohibited\n  text: Use a buying/purchasing agent to transact on the Services unless expressly permitted.\nsignals:\n  aipref_header: false\n  content_signals:\
  \ false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.elyrasystems.com\n"
source_yaml_url: https://artifacts.apis.io/elyra/ai-preferences/elyra-ai-preferences.yml
stated_fields:
- agent_actions
- agent_purchases
summary_line: 2 quoted statements, read from Elyra's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Restaurant Technology
- Reservations
- Artificial Intelligence
- Hospitality
- Voice Agents
- Software-as-a-Service
---
