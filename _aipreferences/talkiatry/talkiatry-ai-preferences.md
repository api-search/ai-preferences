---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Automated tools like scrapers, crawlers, or robots are not allowed for accessing, copying, or bypassing Platform protections.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: The medical service provider, its affiliates, and its third-party providers may use artificial intelligence (AI) and other machine learning technologies for your treatment, payment, or healthcare operations such as the improvement and coordination of care.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.talkiatry.com/llms.txt
    x-probed: https://www.talkiatry.com
  train_ai:
    stance: conditional
    text: To improve the functionality and accuracy of its AI tools, the Provider may use your data in accordance with all applicable laws, including the Health Insurance Portability and Accountability Act.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Talkiatry
provenance_date: '2026-11-10'
provider_name: Talkiatry
provider_slug: talkiatry
slug: talkiatry-ai-preferences
source_date: '2026-11-10'
source_filename: talkiatry-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.talkiatry.com/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Talkiatry\naid: talkiatry\nurl: https://www.talkiatry.com/terms-of-use\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: To improve the functionality and accuracy of its AI tools, the Provider may use your data in accordance\n    with all applicable laws, including the Health Insurance Portability and Accountability Act.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: The medical service provider, its affiliates, and its third-party providers may use artificial intelligence\n    (AI) and other machine learning technologies for your treatment, payment,\
  \ or healthcare operations such as the\n    improvement and coordination of care.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Automated tools like scrapers, crawlers, or robots are not allowed for accessing, copying, or bypassing\n    Platform protections.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.talkiatry.com/llms.txt\n  x-probed: https://www.talkiatry.com\n"
source_yaml_url: https://artifacts.apis.io/talkiatry/ai-preferences/talkiatry-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Talkiatry's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Healthcare
- Mental Health
- Telehealth
- Telepsychiatry
- Psychiatry
- Behavioral Health
- Digital Health
---
