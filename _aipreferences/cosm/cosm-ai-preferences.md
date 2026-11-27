---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use robots, spiders, scripts, service, software or any manual or automatic device, tool or process designed to data mine or scrape the Cosm Content, data or information from the Site or the Services
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: prohibited
    text: Cosm reserves the right to cancel any tickets purchased using automated software, bots, or other technological means designed to purchase tickets in excess of stated purchase limits or to circumvent security measures.
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.cosm.com
  train_ai:
    stance: prohibited
    text: use the Cosm Content for the development of any software program, including, but not limited to, training a machine learning (ML) or artificial intelligence (AI) system
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Cosm
provenance_date: '2026-11-09'
provider_name: Cosm
provider_slug: cosm
slug: cosm-ai-preferences
source_date: '2026-11-09'
source_filename: cosm-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.cosm.com/legal/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Cosm\naid: cosm\nurl: https://www.cosm.com/legal/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: use the Cosm Content for the development of any software program, including, but not limited to, training\n    a machine learning (ML) or artificial intelligence (AI) system\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use robots, spiders, scripts, service, software or any manual or automatic device, tool or process designed\n    to data mine\
  \ or scrape the Cosm Content, data or information from the Site or the Services\nagent_purchases:\n  stance: prohibited\n  text: Cosm reserves the right to cancel any tickets purchased using automated software, bots, or other technological\n    means designed to purchase tickets in excess of stated purchase limits or to circumvent security measures.\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.cosm.com\n"
source_yaml_url: https://artifacts.apis.io/cosm/ai-preferences/cosm-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
- agent_purchases
summary_line: 3 quoted statements, read from Cosm's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Immersive Experiences
- Entertainment
- Media
- Sports
- Venues
- Display Technology
- Planetarium
- Content Production
---
