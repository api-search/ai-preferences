---
claim_count: 2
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
    stance: allowed
    text: access to a range of integrated tools powered by artificial intelligence (AI).
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://smartadvocate.com
  train_ai:
    stance: conditional
    text: may be used in aggregated, anonymized, or de-identified form for the purposes of developing, training, and improving machine learning models, artificial intelligence systems, and other related technologies.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: SmartAdvocate
provenance_date: '2026-11-10'
provider_name: SmartAdvocate
provider_slug: smartadvocate
slug: smartadvocate-ai-preferences
source_date: '2026-11-10'
source_filename: smartadvocate-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.smartadvocate.com/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: SmartAdvocate\naid: smartadvocate\nurl: https://www.smartadvocate.com/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: conditional\n  text: may be used in aggregated, anonymized, or de-identified form for the purposes of developing, training, and\n    improving machine learning models, artificial intelligence systems, and other related technologies.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: access to a range of integrated tools powered by artificial intelligence (AI).\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n\
  \  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://smartadvocate.com\n"
source_yaml_url: https://artifacts.apis.io/smartadvocate/ai-preferences/smartadvocate-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
summary_line: 2 quoted statements, read from SmartAdvocate's own page on 2026-11-10.
synthetic: false
tags:
- Legal Tech
- Case Management
- Software
- Litigation
- Cloud
---
