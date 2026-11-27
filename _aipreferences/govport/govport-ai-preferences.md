---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use any automated process or service (such as a bot, a spider, or periodic caching of information stored by GovPort) to access or use the Service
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
    content_signals: true
    llms_txt_url: null
    x-probed: https://www.govport.com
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
name: Govport
provenance_date: '2026-11-09'
provider_name: Govport
provider_slug: govport
slug: govport-ai-preferences
source_date: '2026-11-09'
source_filename: govport-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.govport.com/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Govport\naid: govport\nurl: https://www.govport.com/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use any automated process or service (such as a bot, a spider, or periodic caching of information stored\n    by GovPort) to access or use the Service\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n\
  \  llms_txt_url: null\n  x-probed: https://www.govport.com\n"
source_yaml_url: https://artifacts.apis.io/govport/ai-preferences/govport-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Govport's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Government Contracting
- GovCon
- Compliance
- Subcontractor Management
- Software-as-a-Service
- GovTech
---
