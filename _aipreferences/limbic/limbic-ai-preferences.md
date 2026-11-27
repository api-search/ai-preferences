---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: not collect or harvest any information or data from any Service or our systems or attempt to decipher any transmissions to or from the servers running any Service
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
    x-probed: https://limbic.ai
  train_ai:
    stance: conditional
    text: the Company may make, and will own all intellectual property rights in, an anonymized copy of such data (so that it cannot be attributed to any identifiable individual), which it may use for its own commercial purposes (including to train the model used to generate Limbic Generated Data).
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Limbic
provenance_date: '2026-11-09'
provider_name: Limbic
provider_slug: limbic
slug: limbic-ai-preferences
source_date: '2026-11-09'
source_filename: limbic-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.limbic.ai/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Limbic\naid: limbic\nurl: https://www.limbic.ai/terms-of-use\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: the Company may make, and will own all intellectual property rights in, an anonymized copy of such data\n    (so that it cannot be attributed to any identifiable individual), which it may use for its own commercial purposes\n    (including to train the model used to generate Limbic Generated Data).\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n\
  \  text: not collect or harvest any information or data from any Service or our systems or attempt to decipher any\n    transmissions to or from the servers running any Service\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://limbic.ai\n"
source_yaml_url: https://artifacts.apis.io/limbic/ai-preferences/limbic-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Limbic's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Healthcare
- Mental Health
- Artificial Intelligence
- Clinical Decision Support
- Digital Health
- Medical Devices
- Behavioral Health
- NHS
---
