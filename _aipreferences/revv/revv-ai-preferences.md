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
    text: Revv is aided by Revv AI which facilitates reviewing and analyzing contracts, documents, data, or other information.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.revv.so
  train_ai:
    stance: conditional
    text: We may aggregate statistical information related to the performance of the Services for purposes of training, updating, and/or improving the Services, provided that such information does not identify You as the source of such data
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Revv
provenance_date: '2026-11-10'
provider_name: Revv
provider_slug: revv
slug: revv-ai-preferences
source_date: '2026-11-10'
source_filename: revv-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.revv.so/termsofuse.html
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Revv\naid: revv\nurl: https://www.revv.so/termsofuse.html\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: We may aggregate statistical information related to the performance of the Services for purposes of training,\n    updating, and/or improving the Services, provided that such information does not identify You as the source\n    of such data\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Revv is aided by Revv AI which facilitates reviewing and analyzing contracts, documents, data, or other\n    information.\nagent_onboarding:\n  stance: unstated\n\
  \  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.revv.so\n"
source_yaml_url: https://artifacts.apis.io/revv/ai-preferences/revv-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
summary_line: 2 quoted statements, read from Revv's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Document Automation
- E-Signature
- Contract Management
- Sales Enablement
- Workflow Automation
- Software-as-a-Service
---
