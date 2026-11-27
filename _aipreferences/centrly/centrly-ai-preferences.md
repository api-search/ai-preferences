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
    text: If you have elected for certain additional features and functionalities that include the use of machine learning (AI) tools “ML Tools” then you understand and agree to the following
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://centrl.ai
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
name: Centrly
provenance_date: '2026-11-09'
provider_name: Centrly
provider_slug: centrly
slug: centrly-ai-preferences
source_date: '2026-11-09'
source_filename: centrly-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.centrl.ai/legal/terms-of-use-for-guests/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Centrly\naid: centrly\nurl: https://www.centrl.ai/legal/terms-of-use-for-guests/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: If you have elected for certain additional features and functionalities that include the use of machine\n    learning (AI) tools “ML Tools” then you understand and agree to the following\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n\
  \  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://centrl.ai\n"
source_yaml_url: https://artifacts.apis.io/centrly/ai-preferences/centrly-ai-preferences.yml
stated_fields:
- ai_use
summary_line: 1 quoted statement, read from Centrly's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Data Integration
- Workflow Automation
- Software-as-a-Service
- Enterprise
---
