---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use any data mining, robots or similar data gathering or extraction methods
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: 'You may not use Trufla AI Functions or Output: (1) To develop foundation models or other large-scale models that compete with Trufla or Trufla AI Functions'
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.trufla.com/llms.txt
    x-probed: https://www.trufla.com
  train_ai:
    stance: allowed
    text: Trufla may (i) Collect, analyze, and use Anonymized Data to operate, enhance, improve, and develop AI Functions, including through model training
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Trufla
provenance_date: '2026-11-10'
provider_name: Trufla
provider_slug: trufla
slug: trufla-ai-preferences
source_date: '2026-11-10'
source_filename: trufla-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.trufla.com/legal/terms-of-service/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Trufla\naid: trufla\nurl: https://www.trufla.com/legal/terms-of-service/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\n  sources:\n  - https://www.trufla.com/legal/acceptable-use-policy/\n  - https://www.trufla.com/legal/terms-of-service/\ntrain_ai:\n  stance: allowed\n  text: Trufla may (i) Collect, analyze, and use Anonymized Data to operate, enhance, improve, and develop AI Functions,\n    including through model training\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: 'You may not use Trufla AI Functions or Output: (1) To develop foundation models or other large-scale\
  \ models\n    that compete with Trufla or Trufla AI Functions'\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use any data mining, robots or similar data gathering or extraction methods\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.trufla.com/llms.txt\n  x-probed: https://www.trufla.com\n"
source_yaml_url: https://artifacts.apis.io/trufla/ai-preferences/trufla-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Trufla's own page on 2026-11-10.
synthetic: false
tags:
- Insurance
- Canada
- Property and Casualty
- Insurtech
- Brokerage
- Agency Management
- CSIO
- Policy Administration
- Quote Bind Issue
- Digital Distribution
---
