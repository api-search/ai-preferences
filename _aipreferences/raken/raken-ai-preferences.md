---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: (ix) not to access (or attempt to access) any of the Services by means other than through the user interface that is provided by Raken for such purpose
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
    x-probed: https://www.rakenapp.com
  train_ai:
    stance: allowed
    text: to train artificial intelligence models, and for other development, diagnostic and corrective purposes in connection with the Services
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Raken
provenance_date: '2026-11-10'
provider_name: Raken
provider_slug: raken
slug: raken-ai-preferences
source_date: '2026-11-10'
source_filename: raken-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.rakenapp.com/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Raken\naid: raken\nurl: https://www.rakenapp.com/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: allowed\n  text: to train artificial intelligence models, and for other development, diagnostic and corrective purposes in\n    connection with the Services\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: (ix) not to access (or attempt to access) any of the Services by means other than through the user interface\n    that is provided\
  \ by Raken for such purpose\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.rakenapp.com\n"
source_yaml_url: https://artifacts.apis.io/raken/ai-preferences/raken-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Raken's own page on 2026-11-10.
synthetic: false
tags:
- Construction
- Construction Management
- Daily Reporting
- Field Management
- Time Tracking
- Production Tracking
- Safety
- Toolbox Talks
- Checklists
- Observations
- Project
- Subcontractors
- General Contractors
- Heavy Civil
- Job Site
- Mobile
- Photos
- Equipment Tracking
- Materials
- Budgets
- Workforce
---
