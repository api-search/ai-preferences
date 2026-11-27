---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: '"Crawls," "scrapes," or "spiders" any page, data, or portion of or relating to the Services or Content (through use of manual or automated means);'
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
    llms_txt_url: https://us2.ai/llms.txt
    x-probed: https://us2.ai
  train_ai:
    stance: conditional
    text: On the Settings page of https://app.Us2.ai you can choose to opt in or out of allowing our algorithms to continuously learn and improve on the non-personally identifiable data uploaded, in order to improve the accuracy and functionality of the Services.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Us2.ai
provenance_date: '2026-11-10'
provider_name: Us2.ai
provider_slug: us2ai
slug: us2ai-ai-preferences
source_date: '2026-11-10'
source_filename: us2ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://us2.ai/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Us2.ai\naid: us2ai\nurl: https://us2.ai/terms/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: conditional\n  text: On the Settings page of https://app.Us2.ai you can choose to opt in or out of allowing our algorithms to\n    continuously learn and improve on the non-personally identifiable data uploaded, in order to improve the accuracy\n    and functionality of the Services.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: '\"Crawls,\" \"scrapes,\"\
  \ or \"spiders\" any page, data, or portion of or relating to the Services or Content\n    (through use of manual or automated means);'\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://us2.ai/llms.txt\n  x-probed: https://us2.ai\n"
source_yaml_url: https://artifacts.apis.io/us2ai/ai-preferences/us2ai-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Us2.ai's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Healthcare
- Cardiology
- Echocardiography
- Artificial Intelligence
- Medical Imaging
- DICOM
- Diagnostics
---
