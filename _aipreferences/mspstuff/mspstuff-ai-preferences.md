---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use automated means to extract data or Output from the Service other than through the access methods we provide
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: The in-app engine runs on our servers using third-party AI model providers listed at https://www.mspstuff.io/subprocessors , which process the questions and the data needed to answer them on our behalf.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.mspstuff.io/llms.txt
    x-probed: https://mspstuff.io
  train_ai:
    stance: prohibited
    text: We do not use Customer Data to train AI models, and our agreements with our AI model providers do not allow them to train their models on Customer Data.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: AutomatedMSP,
provenance_date: '2026-11-10'
provider_name: AutomatedMSP,
provider_slug: mspstuff
slug: mspstuff-ai-preferences
source_date: '2026-11-10'
source_filename: mspstuff-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.mspstuff.io/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: 'AutomatedMSP, '\naid: mspstuff\nurl: https://www.mspstuff.io/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We do not use Customer Data to train AI models, and our agreements with our AI model providers do not allow\n    them to train their models on Customer Data.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: The in-app engine runs on our servers using third-party AI model providers listed at https://www.mspstuff.io/subprocessors\n    , which process the questions and the data needed to answer them on our behalf.\nagent_onboarding:\n\
  \  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use automated means to extract data or Output from the Service other than through the access methods we\n    provide\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.mspstuff.io/llms.txt\n  x-probed: https://mspstuff.io\n"
source_yaml_url: https://artifacts.apis.io/mspstuff/ai-preferences/mspstuff-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from AutomatedMSP,'s own page on 2026-11-10.
synthetic: false
tags:
- Company
- MSP
- Artificial Intelligence
- Automation
- Software-as-a-Service
---
