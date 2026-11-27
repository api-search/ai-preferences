---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: “Customer” specifically agrees not to access, or attempt to access, the APPCIRCLE through any automated means.
  agent_onboarding:
    stance: prohibited
    text: use automated means to create and manage Users and use the Service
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
    llms_txt_url: https://appcircle.io/llms.txt
    x-probed: https://appcircle.io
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
name: Appcircle
provenance_date: '2026-11-09'
provider_name: Appcircle
provider_slug: appcircle-io
slug: appcircle-io-ai-preferences
source_date: '2026-11-09'
source_filename: appcircle-io-ai-preferences.yml
source_heading: AI Preferences
source_page: https://appcircle.io/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Appcircle\naid: appcircle-io\nurl: https://appcircle.io/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: use automated means to create and manage Users and use the Service\nagent_actions:\n  stance: prohibited\n  text: “Customer” specifically agrees not to access, or attempt to access, the APPCIRCLE through any automated\n    means.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals:\
  \ true\n  ai_txt_url: null\n  llms_txt_url: https://appcircle.io/llms.txt\n  x-probed: https://appcircle.io\n"
source_yaml_url: https://artifacts.apis.io/appcircle-io/ai-preferences/appcircle-io-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
summary_line: 2 quoted statements, read from Appcircle's own page on 2026-11-09.
synthetic: false
tags:
- Mobile
- CI/CD
- Automation
- iOS
- Android
---
