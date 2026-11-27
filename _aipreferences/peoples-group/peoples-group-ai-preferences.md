---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You agree not to use any device, software, or routine to interfere with the proper working of the Website.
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
    x-probed: https://www.peoplesgroup.com
  train_ai:
    stance: prohibited
    text: You may not use any content on the Website to train any artificial intelligence (AI) or a similar system without the express prior written consent of Peoples Group.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Peoples Group
provenance_date: '2026-11-10'
provider_name: Peoples Group
provider_slug: peoples-group
slug: peoples-group-ai-preferences
source_date: '2026-11-10'
source_filename: peoples-group-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.peoplesgroup.com/about-us/legal/terms-and-conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Peoples Group\naid: peoples-group\nurl: https://www.peoplesgroup.com/about-us/legal/terms-and-conditions\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: You may not use any content on the Website to train any artificial intelligence (AI) or a similar system\n    without the express prior written consent of Peoples Group.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: You agree not to use any device, software, or routine to interfere with the proper\
  \ working of the Website.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.peoplesgroup.com\n"
source_yaml_url: https://artifacts.apis.io/peoples-group/ai-preferences/peoples-group-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Peoples Group's own page on 2026-11-10.
synthetic: false
tags:
- Payments
- Canada
- Banking as a Service
- Card Issuing
- Money Movement
- Interac e-Transfer
- EFT
- Bill Payments
- Merchant Acquiring
- Real-Time Payments
- ISO 20022
- BIN Sponsorship
---
