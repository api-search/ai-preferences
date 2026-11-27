---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You may not use any automated programs; data mining tools, web-crawlers or other data gathering or extraction tools in connection with your use of the Application, our website or the Services;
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
    x-probed: https://slingshotai.com
  train_ai:
    stance: conditional
    text: If you opt-in, it also may be used for the purpose of training or grounding an artificial intelligence or machine learning model, as described above, in connection with the Services
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Slingshot AI
provenance_date: '2026-11-10'
provider_name: Slingshot AI
provider_slug: slingshot-ai
slug: slingshot-ai-ai-preferences
source_date: '2026-11-10'
source_filename: slingshot-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.talktoash.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Slingshot AI\naid: slingshot-ai\nurl: https://www.talktoash.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: If you opt-in, it also may be used for the purpose of training or grounding an artificial intelligence or\n    machine learning model, as described above, in connection with the Services\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: You may not use any automated programs; data mining tools, web-crawlers or other data gathering\
  \ or extraction\n    tools in connection with your use of the Application, our website or the Services;\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://slingshotai.com\n"
source_yaml_url: https://artifacts.apis.io/slingshot-ai/ai-preferences/slingshot-ai-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Slingshot AI's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Mental Health
- Artificial Intelligence
- Healthcare
- Digital Therapeutics
- Chatbots
- Consumer App
---
