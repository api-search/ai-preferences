---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: unstated
    text: null
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: AI Assist will process only the data that is provided or made available by You.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.devo.com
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
name: Devo
provenance_date: '2026-11-09'
provider_name: Devo
provider_slug: devo
slug: devo-ai-preferences
source_date: '2026-11-09'
source_filename: devo-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.devo.com/legal-hub/devo-terms-of-service/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Devo\naid: devo\nurl: https://www.devo.com/legal-hub/devo-terms-of-service/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: AI Assist will process only the data that is provided or made available by You.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.devo.com\n"
source_yaml_url: https://artifacts.apis.io/devo/ai-preferences/devo-ai-preferences.yml
stated_fields:
- ai_use
summary_line: 1 quoted statement, read from Devo's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Cybersecurity
- SIEM
- Security
- Security Data Platform
- Threat Detection
- Log Management
- Analytics
- Observability
- Query API
---
