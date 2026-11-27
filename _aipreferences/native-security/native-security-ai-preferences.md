---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use any robot, spider, site search or retrieval application, or any other process to retrieve, index, and/or data-mine the Content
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
    x-probed: https://native.security
  train_ai:
    stance: conditional
    text: Your data is not used to train, retrain, or otherwise improve AI or machine learning models in a way that would make such data accessible to other customers or third parties.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Native Security
provenance_date: '2026-11-10'
provider_name: Native Security
provider_slug: native-security
slug: native-security-ai-preferences
source_date: '2026-11-10'
source_filename: native-security-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.native.security/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Native Security\naid: native-security\nurl: https://www.native.security/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: Your data is not used to train, retrain, or otherwise improve AI or machine learning models in a way that\n    would make such data accessible to other customers or third parties.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use any robot, spider, site search or retrieval application, or any other process to\
  \ retrieve, index, and/or\n    data-mine the Content\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://native.security\n"
source_yaml_url: https://artifacts.apis.io/native-security/ai-preferences/native-security-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Native Security's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Security
- Cloud Security
- Cloud
- Compliance
- Governance
- Multi-Cloud
- AI Security
---
