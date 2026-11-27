---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use or launch any automated system (including without limitation, “robots” and “spiders”) to access the Site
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
    x-probed: https://oosto.com
  train_ai:
    stance: conditional
    text: may not be used, modified, copied, distributed, transmitted, broadcast, displayed, sold, licensed, de-compiled, or otherwise exploited for any other purposes whatsoever without our prior written consent
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Oosto
provenance_date: '2026-11-10'
provider_name: Oosto
provider_slug: oosto
slug: oosto-ai-preferences
source_date: '2026-11-10'
source_filename: oosto-ai-preferences.yml
source_heading: AI Preferences
source_page: https://oosto.com/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Oosto\naid: oosto\nurl: https://oosto.com/terms/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: may not be used, modified, copied, distributed, transmitted, broadcast, displayed, sold, licensed, de-compiled,\n    or otherwise exploited for any other purposes whatsoever without our prior written consent\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use or launch any automated system (including without limitation, “robots” and “spiders”) to access\
  \ the\n    Site\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://oosto.com\n"
source_yaml_url: https://artifacts.apis.io/oosto/ai-preferences/oosto-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Oosto's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Enterprise
- Facial Recognition
- Computer Vision
- Video Analytics
- Physical Security
- Access Control
- Artificial Intelligence
- Biometrics
- Acquired
- Surveillance
- Edge AI
- watchlist-alerting
- Visitor Management
- Israel
---
