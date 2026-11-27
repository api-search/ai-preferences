---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You may not obtain or attempt to obtain any materials or information through any means not intentionally made available or provided for through the Site.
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
    llms_txt_url: https://www.truelook.com/llms.txt
    x-probed: https://truelook.com
  train_ai:
    stance: conditional
    text: Before any content or data is used for AI/ML purposes, it will be anonymized and aggregated to ensure that no personally identifiable information is included.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: TrueLook
provenance_date: '2026-11-10'
provider_name: TrueLook
provider_slug: truelook
slug: truelook-ai-preferences
source_date: '2026-11-10'
source_filename: truelook-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.truelook.com/terms-conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: TrueLook\naid: truelook\nurl: https://www.truelook.com/terms-conditions\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: conditional\n  text: Before any content or data is used for AI/ML purposes, it will be anonymized and aggregated to ensure that\n    no personally identifiable information is included.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: You may not obtain or attempt to obtain any materials or information through any means not intentionally\n\
  \    made available or provided for through the Site.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.truelook.com/llms.txt\n  x-probed: https://truelook.com\n"
source_yaml_url: https://artifacts.apis.io/truelook/ai-preferences/truelook-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from TrueLook's own page on 2026-11-10.
synthetic: false
tags:
- Construction
- Security
- Artificial Intelligence
- Video
- Monitoring
- Software-as-a-Service
---
