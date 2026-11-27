---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use any robot, spider, or other programmatic or automatic device, including automated dial-in or inquiry devices, to obtain information from the Online Services or otherwise monitor or copy any portion of the Online Services
  agent_onboarding:
    stance: prohibited
    text: Accounts may be created only by the individual that is the subject of the account and may not be transferred.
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
    llms_txt_url: https://www.acehardware.com/llms.txt
    x-probed: https://www.acehardware.com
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
name: Ace Hardware
provenance_date: '2026-11-09'
provider_name: Ace Hardware
provider_slug: ace-hardware
slug: ace-hardware-ai-preferences
source_date: '2026-11-09'
source_filename: ace-hardware-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.acehardware.com/customer-service-center/safety-security-privacy#terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Ace Hardware\naid: ace-hardware\nurl: https://www.acehardware.com/customer-service-center/safety-security-privacy#terms-of-use\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: Accounts may be created only by the individual that is the subject of the account and may not be transferred.\nagent_actions:\n  stance: prohibited\n  text: use any robot, spider, or other programmatic or automatic device, including automated dial-in or\
  \ inquiry\n    devices, to obtain information from the Online Services or otherwise monitor or copy any portion of the Online\n    Services\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.acehardware.com/llms.txt\n  x-probed: https://www.acehardware.com\n"
source_yaml_url: https://artifacts.apis.io/ace-hardware/ai-preferences/ace-hardware-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
summary_line: 2 quoted statements, read from Ace Hardware's own page on 2026-11-09.
synthetic: false
tags:
- Retail
- Hardware
- Home Improvement
- Tools
- Paint
- Cooperative
- EDI
- Affiliates
---
