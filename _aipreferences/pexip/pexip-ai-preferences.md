---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Prohibited activities include, but are not limited to, large-scale machine-generated calls, mass repetitive messaging, and any bulk or atypical usage that significantly deviates from standard business practices and purposes.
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
    x-probed: https://pexip.com
  train_ai:
    stance: prohibited
    text: Pexip will ensure that Customer Data will not be used to train and improve AI models.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Pexip
provenance_date: '2026-11-10'
provider_name: Pexip
provider_slug: pexip
slug: pexip-ai-preferences
source_date: '2026-11-10'
source_filename: pexip-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.pexip.com/legal/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Pexip\naid: pexip\nurl: https://www.pexip.com/legal/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Pexip will ensure that Customer Data will not be used to train and improve AI models.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Prohibited activities include, but are not limited to, large-scale machine-generated calls, mass repetitive\n    messaging, and any bulk or atypical usage that significantly deviates from standard business practices\
  \ and purposes.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://pexip.com\n"
source_yaml_url: https://artifacts.apis.io/pexip/ai-preferences/pexip-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Pexip's own page on 2026-11-10.
synthetic: false
tags:
- Video
- Communications
- Cloud
- Security
- Enterprise
---
