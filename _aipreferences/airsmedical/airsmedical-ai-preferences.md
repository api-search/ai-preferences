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
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://airsmed.com/llms.txt
    x-probed: https://airsmed.com
  train_ai:
    stance: conditional
    text: 'AIRS shall have an irrevocable, non-exclusive, royalty-free, worldwide, perpetual right to access and use Customer Data (which may also include Personal Information) in compliance with Privacy/Security Laws: (a) as necessary to provide the Software to You; (b) to identify or resolve technical problems with the Software; or (c) to enhance the Software and its respective components and create new features thereof.'
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: AIRS Medical
provenance_date: '2026-11-09'
provider_name: AIRS Medical
provider_slug: airsmedical
slug: airsmedical-ai-preferences
source_date: '2026-11-09'
source_filename: airsmedical-ai-preferences.yml
source_heading: AI Preferences
source_page: https://airsmed.com/terms-and-conditions/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: AIRS Medical\naid: airsmedical\nurl: https://airsmed.com/terms-and-conditions/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: 'AIRS shall have an irrevocable, non-exclusive, royalty-free, worldwide, perpetual right to access and use\n    Customer Data (which may also include Personal Information) in compliance with Privacy/Security Laws: (a) as\n    necessary to provide the Software to You; (b) to identify or resolve technical problems with the Software; or\n    (c) to enhance the Software and its respective components and create new features thereof.'\ntrain_genai:\n  stance: unstated\n\
  \  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://airsmed.com/llms.txt\n  x-probed: https://airsmed.com\n"
source_yaml_url: https://artifacts.apis.io/airsmedical/ai-preferences/airsmedical-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from AIRS Medical's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Healthcare
- Medical Imaging
- MRI
- Radiology
- Artificial Intelligence
- Medical Devices
- DICOM
---
